This page discusses how to configure an Aspen tool to use multiple threads.

# Introduction

## Context

There are other articles/videos/textbooks dedicated to [what a thread is](https://www.google.com/search?source=hp&ei=y9emXauZF_Km_QbhsL_gDg&q=what+is+a+thread+in+computing&oq=what+is+a+thread&gs_l=psy-ab.3.5.0l10.369.2591..7294...0.0..2.341.2085.4j4j3j2......0....1..gws-wiz.......0i131.ijhxELiTsMo). For the sake of this page you can think of a thread as "a worker". If you increase the number of workers assigned to a task: it will get done faster.

By default a tool in Aspen runs on exactly one thread, but with a little extra Java coding it can run on multiple threads.

# Implementation

Creating new threads is easy (see the [Thread](https://docs.oracle.com/javase/7/docs/api/java/lang/Thread.html) or [Executor](https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/Executor.html) classes), but if you want to write good Aspen tools you need to keep the following in mind:
1. The original thread an Aspen tool runs on may die -- either because of an error or because a user cancelled it. When that happens: all your helper threads need to safely abort too. If you have orphaned threads that do not safely exit: you could leave open database connections, cause memory leaks, or otherwise slow down the server. (Eventually this may require restarting a server to reset things. This may make you very unpopular very fast.)
2. Similarly you need to be extra sure that if one of your helper threads throws an exception then your original thread is notified about it. You don't want your original thread to signal to Aspen that everything executed normally if it didn't.
3. There are important differences between a "thread" and a "database connection", but for the sake of this article: let's assume they're practically the same thing. (Because most of the time every worker thread your tool will create will need to talk to the database.) The JVM probably generously allows for hundreds or thousands of threads, but your database will probably only support dozens of connections at a time. I recommend starting small -- maybe with 4-10 threads -- and test drive that for a while to make sure it doesn't negatively effect anything.
4. You should have a unique X2Broker object for every thread. X2Brokers (and their transactions) are not thread-safe.
5. Ideally most Aspen tools are passed to a special server called the "reports server" to execute. This keeps the app servers free to respond to users. But some tools -- either by rare necessity or by accident -- end up running on the app server. If you multithread tools that run on the app server: it may negatively impact user's experience. So keep in mind which server your tool is running on, and be extra cautious if you're adding strain to an app server.
6. Your threads will probably need to communicate data back and forth. You need to make sure all the data structures you interact with (Maps, Lists, DataGrids, etc.) are somehow synchronized or used in a thread-safe way. (If you don't: you'll randomly get hard-to-debug errors.) When in doubt: only interact with a data structure inside a synchronized block of code.

So payoffs of multithreading may be high, but the risks are high too. (To be fair though: you don't have to use multithreading to cause serious harm to a server...)

# Example: ThreadedBrokerIterator

The [ThreadedBrokerIterator](https://github.com/mickleness/aspen-birdcage/blob/master/src/org/abc/tools/ThreadedBrokerIterator.java) is an example of a class that takes all of the above considerations into account. This iterates over a set of data and uses a pool of threads to evaluate each element. This class automatically creates a new X2Broker for you. All you have to do is provide a [BiFunction](https://docs.oracle.com/javase/8/docs/api/java/util/function/BiFunction.html), and every time that function is invoked it's given a new X2Broker. If any of the threads die: then all threads safely exit. (The master thread will throw an exception explaining what happened.)

Suppose your original tool resembles this:

```
Criteria studentCriteria = new Criteria();
studentCriteria.addEqualTo(SisStudent.COL_GRADE_LEVEL, "12");
BeanQuery studentQuery = new BeanQuery(SisStudent.class, studentCriteria);
try(QueryIterator<SisStudent> iter = getBroker().getIteratorByQuery(studentQuery)) {
	while(iter.hasNext()) {
		SisStudent student = iter.next();
		processStudent(student);
	}
}
```

Rewrite it to resemble the following to multithread it using the ThreadedBrokerIterator:
```
Criteria studentCriteria = new Criteria();
studentCriteria.addEqualTo(SisStudent.COL_GRADE_LEVEL, "12");
BeanQuery studentQuery = new BeanQuery(SisStudent.class, studentCriteria);
BiFunction<X2Broker, SisStudent, ?> function = new BiFunction<X2Broker, SisStudent, Object>() {

	@Override
	public Object apply(X2Broker broker, SisStudent student) {
		processStudent(broker, student);
	}
	
};
int threadCount = 4;
ThreadedBrokerIterator<SisStudent, ?> multithreading = new ThreadedBrokerIterator(m_privilegeSet, function, threadCount, null);
multithreading.run(getBroker(), studentQuery);
```

Note that the processStudent method originally didn't accept an X2Broker. Originally that method could just call getBroker() to return its broker. But now we have to pass in an X2Broker, so we can be sure each thread has its own broker.

You'll also need a PrivilegeSet:

```
PrivilegeSet m_privilegeSet;

@Override
protected void saveState(UserDataContainer userData) {
	super.saveState(userData);
    m_privilegeSet = userData.getPrivilegeSet();
}
```

That's all there is to it. Now (preferably after code review) deploy this (preferably on a test site) and see if your execution time is approximately 1/4th of what it used to be.

# Sample Results

I recently worked on a tool that took over two hours to complete. Here is a chart of its execution time as I increased the number of threads:

<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vReMHUlr50ef4X1JReBvGVyGA_m9CopfUf9mBjl7jBtoOtFEMmnjUCyQU-AoY4TbDbAN_PUlRjxo1Wb/pubchart?oid=617488814&amp;format=image" alt="This image compares the actual execution time with the projected execution time.">

By the time I reached 8 threads: the tool completed in about 20 minutes.

The graph also includes a "Projected" data set that shows the original time divided by the number of threads. In an ideal world: if you have four threads your tool should be exactly four times faster. But this graph shows that's not the case; our actual execution time is always a little more expensive. (I'm not sure what causes this, but my first guesses would include the costs of synchronizing data structures and/or database-related slowdowns.)