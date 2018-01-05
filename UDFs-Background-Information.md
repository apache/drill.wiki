## Introduction

Drill provides [documentation](http://drill.apache.org/docs/develop-custom-functions/) about how to create a User Defined Function (UDF). The information is procedural and walks you through the steps. While this is a great start, some people would like to know what is happening "behind the scenes." That is the topic of this page.

To avoid excessive duplication, this page assumes you are familiar with the existing [documentation](http://drill.apache.org/docs/develop-custom-functions/). We'll touch on some sections to offer simpler alternates, but mostly count on the Drill documentation for the basics of setting up a Maven project, etc.

At first glance, Drill UDFs appear to have an odd structure. After all, Java supports functions and that is all a UDF is, really. But, it seems that Drill UDFs evolved from [Hive UDFs](https://blog.matthewrathbone.com/2013/08/10/guide-to-writing-hive-udfs.html), then the design was adjusted to fit the code generation model used within Drill's own operators. The result is a complex interface unique to Drill.

A drawback of Drill's interface is that UDFs are very hard to unit test. (We all unit test our code before bolting it onto Drill, don't we? Good, I thought so.)

## Debugging a UDF

The [documentation](http://drill.apache.org/docs/developing-a-simple-function/) explains how to create a project external to Drill to hold your UDF. This is certainly the form you want to use once your code works. But, to debug your UDF, and to look at the source code referenced here, we have to use an alternative structure temporarily.

Drill provides no API in the normal sense. Instead, Drill provides all sources (it is open source.) Drill assumes that each developer (of a UDF, or storage plugin, etc.) will use the sources needed for that project.

Drill also provides [[testing tools|Cluster Fixture Framework]] that we will want to use. But, because of the way has been set up to work with Maven, those tools are available only if your code lives within Drill's `java-exec` package. (Yes, Drill could use some work to improve it's API. Volunteers?)

So, for our function, we will create the following new Java package within `java-exec`: `org.apache.drill.contrib.udfExample`. Here is how:

* Download and build Drill as explained in the [documentation](http://drill.apache.org/docs/compiling-drill-from-source/).
* Using your favorite Git tool, create a new branch from `master` called `udf-example`.
* Use `mvn clean install` to build Drill from sources.
* Load Drill into your favorite IDE (IntelliJ or Eclipse.)
* Within `drill-java-exec`, under `src/main/java`, create the `org.apache.drill.contrib.udfExample` package.
* Within `drill-java-exec`, under `src/test/java`, also create the `org.apache.drill.contrib.udfExample` package.

Why have we done this? So we can now follow good Test-driven-development (TDD) practice and start with a test. Let's deviate from TDD a bit and create a test that passes using the [[test framework|Cluster Fixture Framework]].

In Eclipse:

* Select the test package we just created.
* Choose New &rarr; JUnit Test Case.
* Name: `ExampleUdfTest`.
* Superclass: `org.apache.drill.test.ClusterTest`.
* Click Finish.

You now have a blank test case. We need to do two things to get started.

First, we must put the Apache copyright at the top of the file. Just pick any other Java file in Drill and copy the copyright notice. (If you forget to do that, Drill's build will fail when next you build from Maven.)

Then, we need a magic bit of code that will start an embedded Drillbit for us. (Later we may want to set config options as shown in `org.apache.drill.test.ExampleTest`, but for now we'll use the defaults:

```
public class ExampleUdfTest extends ClusterTest {
  
  @Rule
  public static final BaseDirTestWatcher dirTestWatcher = new BaseDirTestWatcher();
  
  @BeforeClass
  public static void setup() throws Exception {
    startCluster(ClusterFixture.builder(dirTestWatcher));
  }
}
```

(The need for the `dirTestWatcher` may be removed in an upcoming commit; you can use the one in a super class.)

Next, let's create a demo test:

```
  @Test
  public void demoTest() {
    String sql = "SELECT * from `cp`.`customer` LIMIT 3";
    client.queryBuilder().sql(sql).printCsv();
  }
```

Run this test as a JUnit test and verify that it does, in fact, print three lines of output. If so, we now have a handy fixture to use to exercise our UDF as we build it.

## Parameter and Return Value Types

In general, a UDF is a function of zero or more arguments that returns a single value:

```
x = my_udf(a, b, c)
```

Although Drill is schema-free at the level of input files, it turns out Drill is strongly typed internally. As a result, the arguments and return value above must have a declared type. (We'll see later how Drill matches types between your function and the Drill columns stored in [value vectors](http://drill.apache.org/docs/value-vectors/.) So, we really need something more like:

```
String my_udf(String a, int b, int c)
```

Systems such as [Javascript](http://www.oracle.com/technetwork/articles/java/jf14-nashorn-2126515.html) or [Groovy](http://groovy-lang.org) use introspection to get the information directly from Java. 

Drill uses introspection, but with hints based on a set of Drill-defined annotations. For [example](http://drill.apache.org/docs/developing-a-simple-function/):

```
@Param IntHolder in1;
@Param IntHolder in2;
@Output IntHolder out;
```