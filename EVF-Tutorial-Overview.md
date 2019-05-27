# Overview

This tutorial shows how to use the Extended Vector Framework to create a simple format plugin. The EVF framework has also been called the "row set framework" and the "new scan framework". Here we focus on using the framework via a a real-world use case: a specific format plugin based on Drill's "Easy" framework. We'll walk through the steps to convert the plugin from the traditional way to create vectors to an implementation based on the EVF. 

Once you've understood the basics, you can [[explore additional features|https://github.com/paul-rogers/drill/wiki/Developer%27s-Guide-to-the-Enhanced-Vector-Framework#extended-tutorial]] and read the [[background information|https://github.com/paul-rogers/drill/wiki/Developer%27s-Guide-to-the-Enhanced-Vector-Framework#reference-information]].

## The Log Plugin

The Drill log plugin is the focus of this tutorial. A simplified version of this plugin is explained in the [Learning Apache Drill](https://www.amazon.com/Learning-Apache-Drill-Analyze-Distributed/dp/1492032794) book. The version used here is [the one which ships with Drill](https://github.com/apache/drill/tree/master/exec/java-exec/src/main/java/org/apache/drill/exec/store/log).

The focus here is on the conversion to EVF, rather than the details of the plugin. Each plugin has its own internal structure, so we leave it to the reader to map from the log reader to some other plugin.

## Plugin Design

Most format plugins are based on the ["Easy" framework](https://github.com/apache/drill/blob/master/exec/java-exec/src/main/java/org/apache/drill/exec/store/dfs/easy/EasyFormatPlugin.java). EVF extends the "Easy" framework, offering a simplified plugin implementation based on EVF. The Easy framework supports both styles; we select one or the other (or even both) based on a few lines of code.

"Legacy" plugins are based on the idea of a ["record reader"](https://github.com/apache/drill/blob/master/exec/java-exec/src/main/java/org/apache/drill/exec/store/RecordReader.java) (a concept borrowed from Hive.) Unlike the hive record readers, Drill's never read a single record: they all read a batch of records. In EVF, the reader changes to be a ["row batch reader"](https://github.com/apache/drill/blob/master/exec/java-exec/src/main/java/org/apache/drill/exec/physical/impl/scan/RowBatchReader.java) which implements a new batch-focused interface.

In Drill 1.16 and earlier, the [`LogRecordReader`](https://github.com/apache/drill/blob/master/exec/java-exec/src/main/java/org/apache/drill/exec/store/log/LogRecordReader.java) uses a typical method to write to value vectors using the associated `Mutator` class. Other readers tried to be more clever. For example, the "V2" text reader (Drill 1.16 and earlier) worked with direct memory itself, handling its own buffer allocation, offset vector calculations and so on.

With the EVF, we'll replace the `Mutator` (or direct access to vectors) with a [`ColumnWriter`](https://github.com/apache/drill/blob/master/exec/vector/src/main/java/org/apache/drill/exec/vector/accessor/ColumnWriter.java). We'll first do the simplest possible conversion, then look at how to use advanced features, such as type conversions, schema and table properties.

Let's work though the needed changes one-by-one.

***

Next: [[Plugin Revisions|EVF Tutorial Plugin]]