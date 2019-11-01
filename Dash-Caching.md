This page describes a caching architecture for Aspen tools called Dash.

# Getting Started

## Introduction

Dash was primarily developed to speed up Aspen tools. It happens to also reduce the amount of queries we pass to the database, but that isn't its main goal.

In the "Results" section I describe how it reduced a 2.25-hr procedure by 50 minutes, but each tool will see very different results. (Some tools may see no performance gains at all.)

It's worth noting that caching will only get you so far. You'll see bigger performance gains if you [multithread your tool first](https://github.com/mickleness/aspen-birdcage/wiki/Multithreading-Tools).

## Installation

The Dash architecture is packaged as an Aspen tool. You can't run it by itself, but other tools can refer to it as an "External Source" to use it.

To get started:

1. Download the Aspen bundle [here](https://github.com/mickleness/aspen-birdcage/raw/master/target/bundles/Dash%20(Caching%20Layer).bundle).
2. Log in as an administrator in Aspen.
3. In the "Tools" tab, navigate to the "Procedures" side tab.
4. Import the bundle from step 1 (ID "ABC-DASH-CACHE")
5. Adapt other tools to use this procedure. (See next section.)

## Deployment

Choose a tool you want to add this caching layer to and add the procedure "ABC-DASH-CACHE" as an external source.

Then replace your default X2Broker(s) with a special X2Broker created from a Dash object. For many tools all you need to do is this:

```
private transient Dash dash;
private transient X2Broker dashBroker = null;
@Override
public X2Broker getBroker() {
	if (dashBroker == null) {
    		X2Broker parentBroker = super.getBroker();
		dash = new Dash(parentBroker.getPersistenceKey());
		dashBroker = dash.convertToBrokerDash(parentBroker);
	}
	return dashBroker;
}
```

If your tool creates its own brokers you'll need to replace each broker with one that passes through the Dash object.

# Caching Implementation

## Context / Aspen's Built-In Cache

All records in Aspen have a unique ID. Most of the time we just call this the oid ("object identifier"), but you may also think of it as a "primary key".

Aspen has a default cache in memory that can instantly return a record if we know the oid. Like all caches: it may be periodically emptied, and exactly how Aspen decides to keep an object in the cache can change based on several factors. (For example: how much strain is the server under? How much memory is available? How frequently is that record requested? etc.) If something isn't in the cache: requesting it will require talking to the database. But as a rule of thumb: it's safe to assume if you frequently request a bean by its oid then Aspen will probably have it in its cache.

So it's worth noting what Aspen's cache does _not_ do. It looks up a bean based on its oid. But if you look up a bean by any other property (such as an "ID" or a "name" field) then Aspen's cache won't help you, because its cache is indexed only by the oid.

## How Dash Works

The Dash caching layer tries to improve query efficiency in three ways:
1. Results of repetitive queries are cached. For example: if you make a similar-looking request over 100 times, then Dash will start to cache results of those queries.
2. If possible: queries are broken down into OR'ed elements, and those split query terms are separately cached. For example if you search for "gradeLevel='12' or gradeLevel='11'", then Dash may cache those as if they were separate queries.
3. In some cases records are also cached using a [weak references](https://www.baeldung.com/java-weak-reference). This supplements -- but does not replace -- Aspen's default cache.

The Dash caching layer only ever stores oids or weak references to beans. It does not store entire beans (records) in memory.

Dash currently only caches certain types of queries. For example: it currently only supports queries for beans (not columns), and it doesn't support queries whose criteria include subqueries.

A Dash object only caches information for the lifetime of the Aspen tool that's using it. So once your tool finishes: all of Dash's cached information goes away. Also your tool's Dash object (and its cache) is not accessible to any other tool.

# Results

This first version of Dash was developed to improve the performance of a tool that repeatedly called this code for thousands of students:

```
GraduationManager graduationManager;
...
graduationManager.determineGraduationStatus(..)
```

This particular task involves a lot of redundant queries. For example: if you have 10 seniors, maybe 4 of them share the same English class, 3 share the same math class, 2 share the same history class, etc. A lot of our queries heavily overlap previous queries. (But at the same time: of course we need the unique grades for each student too, and those are unique and won't benefit from caching.)

Without Dash the execution time (for a single thread) was 136 minutes, and with Dash the execution time was 85 minutes.

<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vReMHUlr50ef4X1JReBvGVyGA_m9CopfUf9mBjl7jBtoOtFEMmnjUCyQU-AoY4TbDbAN_PUlRjxo1Wb/pubchart?oid=663964882&amp;format=image" alt="Chart showing execution times with/without using Dash with varying numbers of threads">

Two conclusions jump out at me from this chart:
1. [Multithreading](https://github.com/mickleness/aspen-birdcage/wiki/Multithreading-Tools) is the single best thing you can do for performance.
2. Even with multithreading: the Dash execution took about 60% of the time the original execution took.

Here's a chart that shows the Dash execution time as a percent of the original execution time:
<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vReMHUlr50ef4X1JReBvGVyGA_m9CopfUf9mBjl7jBtoOtFEMmnjUCyQU-AoY4TbDbAN_PUlRjxo1Wb/pubchart?oid=391298931&amp;format=image" alt="This chart shows Dash's execution time as a percentage of the original execution time.">

The execution time when we use Dash ranges from 53-62% of the original execution time. The exact numbers you see will vary (a lot) if you apply this to other tools, but these results confirm that Dash is generally making a positive impact.
