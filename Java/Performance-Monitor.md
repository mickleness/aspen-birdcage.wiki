This page describes an Aspen tool "Performance Monitor" that helps developers study other tool's performance.

The customization team's jar includes a tool (the `PerformanceMonitorToolSource`) that profiles where each thread is spending its time.

I recommend developers use this tool to help optimize one tool at a time, but if you're trying to deal with a system-wide slowdown you're probably better off directly taking that up with Follett. This tool is pretty simple, and they have more complex diagnostics and logs to work with.

# Installation

1. Download [this tool bundle](https://github.com/mickleness/aspen-birdcage/blob/master/target/bundles/Performance%20Monitor.bundle).
2. In Aspen: navigate to the "Tools" tab, then to the "Exports" side tab.
3. Under "Options" select "Import Bundle"
4. Select the bundle you downloaded in step #1.
5. Click OK

# Usage

To use this tool:
1. Initiate a long-running tool.
2. Initiate the "Performance Monitor" tool (ID "PERF-MONITOR").

When the performance monitor completes download the resulting zip file and examine its contents.

# Sample Output

Here are the first 100ish lines from profiling the "X-ray Jar Export" tool:

```
Job ID:     1953578
Tool Name:  X-ray Jar Export (IED000001I30fi)
User Login: mylogin (Jeremy Wood)
Parameters: {}

PerformanceTimer Results (120.0 seconds, 1873 snapshots):
     100.0% +-1873 java.lang.Thread.run(Thread.java:745)
     100.0%   +-1873 com.follett.fsc.core.k12.tools.ToolJob.run(ToolJob.java:535)
     100.0%     +-1873 org.abc.tools.exports.XrayExport.run(XrayExport.java:434)
     100.0%       +-1873 org.abc.tools.exports.XrayExport.publishResults(XrayExport.java:581)
     100.0%         +-1873 org.abc.tools.exports.XrayExport$1.write(XrayExport.java:460)
      94.9%           +-1778 org.abc.tools.exports.SourceCodeManager.build(XrayExport.java:6774)
      94.9%           | +-1778 org.abc.tools.exports.ClassWriter.<init>(XrayExport.java:5759)
        .9%           |   +-16 org.abc.tools.exports.ClassWriter.autopopulate(XrayExport.java:5775)
        .9%           |   | +-16 java.lang.Class.getDeclaredFields(Class.java:1916)
      20.0%           |   +-375 org.abc.tools.exports.ClassWriter.autopopulate(XrayExport.java:5780)
=>    20.0%           |   | +-375 java.util.TreeSet.add(TreeSet.java:255)
        .2%           |   +-3 org.abc.tools.exports.ClassWriter.autopopulate(XrayExport.java:5782)
        .2%           |   | +-3 java.lang.Class.getDeclaredConstructors(Class.java:2020)
       2.5%           |   +-46 org.abc.tools.exports.ClassWriter.autopopulate(XrayExport.java:5786)
       2.1%           |   | +-39 java.util.TreeSet.add(TreeSet.java:255)
        .3%           |   | +-6 org.abc.tools.exports.ConstructorWriter.<init>(XrayExport.java:6229)
        .2%           |   | | +-4 java.lang.reflect.Constructor.getGenericParameterTypes(Constructor.java:234)
        .2%           |   | | | +-4 java.lang.reflect.Executable.getGenericParameterTypes(Executable.java:283)
        .2%           |   | | |   +-4 sun.reflect.generics.repository.ConstructorRepository.getParameterTypes(ConstructorRepository.java:94)
        .2%           |   | | |     +-4 sun.reflect.generics.tree.ClassTypeSignature.accept(ClassTypeSignature.java:49)
        .2%           |   | | |       +-4 sun.reflect.generics.visitor.Reifier.visitClassTypeSignature(Reifier.java:125)
        .2%           |   | | |         +-4 sun.reflect.generics.factory.CoreReflectionFactory.makeNamedType(CoreReflectionFactory.java:114)
        .2%           |   | | |           +-4 java.lang.Class.forName(Class.java:348)
        .2%           |   | | +-3 java.lang.Class.getSimpleName(Class.java:1309)
        .2%           |   | +-3 org.abc.tools.exports.ConstructorWriter.<init>(XrayExport.java:6237)
        .2%           |   |   +-3 org.abc.tools.exports.ConstructorWriter.isNestedClassWithArtificialFirstArgument(XrayExport.java:6252)
        .2%           |   |     +-3 java.lang.Class.getDeclaringClass(Class.java:1235)
        .1%           |   +-2 org.abc.tools.exports.ClassWriter.autopopulate(XrayExport.java:5796)
        .1%           |   | +-2 java.util.TreeSet.add(TreeSet.java:255)
       1.5%           |   +-29 org.abc.tools.exports.ClassWriter.autopopulate(XrayExport.java:5804)
       1.5%           |   | +-29 java.lang.Class.getDeclaredMethods(Class.java:1975)
        .2%           |   +-4 org.abc.tools.exports.ClassWriter.autopopulate(XrayExport.java:5814)
        .2%           |   | +-4 java.lang.Class.isEnum(Class.java:3238)
      69.9%           |   +-1310 org.abc.tools.exports.ClassWriter.autopopulate(XrayExport.java:5825)
=>    66.0%           |     +-1236 java.util.TreeSet.add(TreeSet.java:255)
       3.3%           |     +-62 org.abc.tools.exports.MethodWriter.<init>(XrayExport.java:6708)
        .1%           |     | +-2 java.lang.reflect.Method.getTypeParameters(Method.java:214)
        .1%           |     | | +-2 java.lang.reflect.Method.getGenericInfo(Method.java:102)
        .1%           |     | |   +-2 sun.reflect.generics.repository.MethodRepository.make(MethodRepository.java:59)
        .1%           |     | |     +-2 sun.reflect.generics.repository.MethodRepository.<init>(MethodRepository.java:46)
        .1%           |     | |       +-2 sun.reflect.generics.repository.ConstructorRepository.<init>(ConstructorRepository.java:51)
        .1%           |     | |         +-2 sun.reflect.generics.repository.GenericDeclRepository.<init>(GenericDeclRepository.java:49)
        .1%           |     | |           +-2 sun.reflect.generics.repository.AbstractRepository.<init>(AbstractRepository.java:74)
        .1%           |     | |             +-2 sun.reflect.generics.repository.ConstructorRepository.parse(ConstructorRepository.java:43)
        .1%           |     | |               +-2 sun.reflect.generics.repository.ConstructorRepository.parse(ConstructorRepository.java:55)
        .1%           |     | |                 +-2 sun.reflect.generics.parser.SignatureParser.parseMethodSig(SignatureParser.java:171)
        .1%           |     | |                   +-2 sun.reflect.generics.parser.SignatureParser.parseMethodTypeSignature(SignatureParser.java:577)
        .1%           |     | |                     +-2 sun.reflect.generics.parser.SignatureParser.parseReturnType(SignatureParser.java:627)
        .1%           |     | |                       +-2 sun.reflect.generics.parser.SignatureParser.parseTypeSignature(SignatureParser.java:485)
        .1%           |     | |                         +-2 sun.reflect.generics.parser.SignatureParser.parseFieldTypeSignature(SignatureParser.java:283)
        .1%           |     | |                           +-2 sun.reflect.generics.parser.SignatureParser.parseFieldTypeSignature(SignatureParser.java:289)
        .1%           |     | |                             +-2 sun.reflect.generics.parser.SignatureParser.parseClassTypeSignature(SignatureParser.java:310)
        .1%           |     | |                               +-2 sun.reflect.generics.parser.SignatureParser.parsePackageNameAndSimpleClassTypeSignature(SignatureParser.java:346)
        .1%           |     | |                                 +-1 sun.reflect.generics.parser.SignatureParser.parseTypeArguments(SignatureParser.java:402)
       3.3%           |     | +-61 java.lang.reflect.Method.getGenericReturnType(Method.java:255)
       3.3%           |     |   +-61 sun.reflect.generics.repository.MethodRepository.getReturnType(MethodRepository.java:68)
       3.3%           |     |     +-61 sun.reflect.generics.tree.ClassTypeSignature.accept(ClassTypeSignature.java:49)
       2.0%           |     |       +-38 sun.reflect.generics.visitor.Reifier.visitClassTypeSignature(Reifier.java:125)
       2.0%           |     |       | +-38 sun.reflect.generics.factory.CoreReflectionFactory.makeNamedType(CoreReflectionFactory.java:114)
       2.0%           |     |       |   +-38 java.lang.Class.forName(Class.java:348)
       1.1%           |     |       +-21 sun.reflect.generics.visitor.Reifier.visitClassTypeSignature(Reifier.java:138)
       1.1%           |     |       | +-21 sun.reflect.generics.visitor.Reifier.reifyTypeArguments(Reifier.java:68)
        .2%           |     |       |   +-4 sun.reflect.generics.tree.TypeVariableSignature.accept(TypeVariableSignature.java:43)
        .2%           |     |       |   | +-4 sun.reflect.generics.visitor.Reifier.visitTypeVariableSignature(Reifier.java:165)
        .2%           |     |       |   |   +-4 sun.reflect.generics.factory.CoreReflectionFactory.findTypeVariable(CoreReflectionFactory.java:110)
        .1%           |     |       |   |     +-1 sun.reflect.generics.scope.AbstractScope.lookup(AbstractScope.java:92)
        .2%           |     |       |   |     +-3 sun.reflect.generics.scope.AbstractScope.lookup(AbstractScope.java:96)
        .2%           |     |       |   |       +-3 sun.reflect.generics.scope.AbstractScope.lookup(AbstractScope.java:96)
        .2%           |     |       |   |         +-3 sun.reflect.generics.scope.AbstractScope.getEnclosingScope(AbstractScope.java:78)
        .1%           |     |       |   |           +-2 sun.reflect.generics.scope.ClassScope.computeEnclosingScope(ClassScope.java:50)
        .1%           |     |       |   |           | +-2 java.lang.Class.getEnclosingMethod(Class.java:1015)
        .1%           |     |       |   |           +-2 sun.reflect.generics.scope.ClassScope.computeEnclosingScope(ClassScope.java:62)
        .1%           |     |       |   |             +-2 java.lang.Class.getEnclosingClass(Class.java:1277)
       1.0%           |     |       |   +-18 sun.reflect.generics.tree.ClassTypeSignature.accept(ClassTypeSignature.java:49)
        .9%           |     |       |     +-17 sun.reflect.generics.visitor.Reifier.visitClassTypeSignature(Reifier.java:125)
        .9%           |     |       |     | +-17 sun.reflect.generics.factory.CoreReflectionFactory.makeNamedType(CoreReflectionFactory.java:114)
        .9%           |     |       |     |   +-17 java.lang.Class.forName(Class.java:348)
        .1%           |     |       |     +-2 sun.reflect.generics.visitor.Reifier.visitClassTypeSignature(Reifier.java:138)
        .1%           |     |       |       +-2 sun.reflect.generics.visitor.Reifier.reifyTypeArguments(Reifier.java:68)
        .1%           |     |       |         +-2 sun.reflect.generics.tree.ClassTypeSignature.accept(ClassTypeSignature.java:49)
        .1%           |     |       |           +-2 sun.reflect.generics.visitor.Reifier.visitClassTypeSignature(Reifier.java:125)
        .1%           |     |       |             +-2 sun.reflect.generics.factory.CoreReflectionFactory.makeNamedType(CoreReflectionFactory.java:114)
        .1%           |     |       |               +-2 java.lang.Class.forName(Class.java:348)
        .2%           |     |       +-4 sun.reflect.generics.visitor.Reifier.visitClassTypeSignature(Reifier.java:140)
        .2%           |     |         +-4 sun.reflect.generics.factory.CoreReflectionFactory.makeParameterizedType(CoreReflectionFactory.java:105)
        .2%           |     |           +-4 sun.reflect.generics.reflectiveObjects.ParameterizedTypeImpl.make(ParameterizedTypeImpl.java:92)
        .2%           |     |             +-4 sun.reflect.generics.reflectiveObjects.ParameterizedTypeImpl.<init>(ParameterizedTypeImpl.java:50)
        .2%           |     |               +-4 java.lang.Class.getDeclaringClass(Class.java:1235)
        .7%           |     +-14 org.abc.tools.exports.MethodWriter.<init>(XrayExport.java:6709)
        .6%           |       +-12 java.lang.reflect.Method.getGenericParameterTypes(Method.java:283)
        .6%           |         +-12 java.lang.reflect.Executable.getGenericParameterTypes(Executable.java:283)
        .6%           |           +-12 sun.reflect.generics.repository.ConstructorRepository.getParameterTypes(ConstructorRepository.java:94)
        .6%           |             +-12 sun.reflect.generics.tree.ClassTypeSignature.accept(ClassTypeSignature.java:49)
        .6%           |               +-12 sun.reflect.generics.visitor.Reifier.visitClassTypeSignature(Reifier.java:125)
        .6%           |                 +-12 sun.reflect.generics.factory.CoreReflectionFactory.makeNamedType(CoreReflectionFactory.java:114)
        .6%           |                   +-12 java.lang.Class.forName(Class.java:348)
       5.1%           +-96 org.abc.tools.exports.SourceCodeManager.build(XrayExport.java:6775)
        .1%             +-2 org.abc.tools.exports.ClassWriter.write(XrayExport.java:5833)
        .1%             | +-2 java.lang.Class.getSimpleName(Class.java:1309)
        .1%             +-2 org.abc.tools.exports.ClassWriter.write(XrayExport.java:5842)
        .1%             | +-2 org.abc.tools.exports.ClassWriter.populateNameMap(XrayExport.java:5948)
        .1%             |   +-2 java.util.HashMap.put(HashMap.java:611)
```

Lines that take up over 10% of the time are preceded with a "=>" to help draw attention to them. So in this output for example I can see that most of my time went to adding elements to a TreeSet. Now that I know that: I might want to see if I can either add fewer elements to that particular TreeSet or switch to a faster data structure like a HashSet.

Row are indented to show how methods called other methods, and vertical pipes are used to connect consecutive tree nodes.

The output is partially trained to start skipping lines that are buried inside code you can't change. So when it sees its monitoring code inside a "java.util" package: it stops logging those details. (Looking over this output suggests we should enhance this tool also skip packages that start with "sun.reflect"... but the X-ray export is a very unusual tool, and I'd be surprised if other tools called the same methods.)

# Implementation

At any given instant every thread has a [stacktrace](https://stackoverflow.com/questions/3988788/what-is-a-stack-trace-and-how-can-i-use-it-to-debug-my-application-errors). Usually developers are interested in stacktraces because they can identify the exact line of code that triggered an error, but they can more generally tell you exactly which lines of code are being executed at a given time.

The Performance Monitor collects a new stacktrace for every thread every 50 ms or so and collates all that information together to see where threads spend the most time.

In the output above if a row contains "+-96", that means that thread was observed on that line 96 times. This is also represented as a percent (5.1%) of the total samples observed.

If a line of code finishes very quickly: it's possible you'll never see it show up in this output. That doesn't mean that line was never executed; it simply means every time the monitor polled for new stacktraces it never observed that particular line being called.

# Servers

It's worth pointing out that this monitoring tool can only report information on the server it's running on.

So if you're trying to monitor a tool that's running on the app server: you need to run this monitor on the app server. (There is a special input parameter for that.)

If there are multiple servers this tool may end up running on: you just have to try it until the two tools (the one you're monitoring and the monitor) are running on the same server.
