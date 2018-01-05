## Introduction

Drill provides [documentation](http://drill.apache.org/docs/develop-custom-functions/) about how to create a User Defined Function (UDF). The information is procedural and walks you through the steps. While this is a great start, some people would like to know what is happening "behind the scenes." That is the topic of this page.

To avoid excessive duplication, this page assumes you are familiar with the existing [documentation](http://drill.apache.org/docs/develop-custom-functions/). We'll touch on some sections to offer simpler alternates, but mostly count on the Drill documentation for the basics of setting up a Maven project, etc.

At first glance, Drill UDFs appear to have an odd structure. After all, Java supports functions and that is all a UDF is, really. But, it seems that Drill UDFs evolved from [Hive UDFs](https://blog.matthewrathbone.com/2013/08/10/guide-to-writing-hive-udfs.html), then the design was adjusted to fit the code generation model used within Drill's own operators. The result is a complex interface unique to Drill.

A drawback of Drill's interface is that UDFs are very hard to unit test. (We all unit test our code before bolting it onto Drill, don't we? Good, I thought so.)

## Create a Project

Follow the [steps in the documentation](http://drill.apache.org/docs/developing-a-simple-function/) to create a project for your UDF. Not mentioned in the documentation is a shortcut. If you have cloned Drill sources, you can start with a file that Drill provides: `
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

