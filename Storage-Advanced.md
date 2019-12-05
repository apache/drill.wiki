```
    options.readerId = CoreOperatorType.EXAMPLE_SUB_SCAN_VALUE;
    options.nullType = Types.optional(MinorType.VARCHAR);
```

# Advanced Storage Plugin Topics

As you move beyond the basics of your storage plugin, you will run into a number of additional topics. Don't worry about these at first (to keep things simple).


### Operator Type

Notice above that we referenced `CoreOperatorType.EXAMPLE_SUB_SCAN_VALUE`. This is a unique numeric identifier for each operator in Drill. Unfortunately, all operators must be defined in a single global class, which makes it hard to add a true plugin not known to Drill itself. Until this is resolved, you must modify `UserBitShared.proto` to add your operator type:

```
enum CoreOperatorType {
  SINGLE_SENDER = 0;
  ...
  SHP_SUB_SCAN = 65;
  EXAMPLE_SUB_SCAN = 66;
}
```

Choose the next available number for your ID.

Then, rebuild the Protobuf files as described in `protocol/readme.txt`.

## Bootstrap Config

Optionally create the default config, if any, you want for a newly-installed Drill. These defaults are also available to unit tests.

* Create the file `bootstrap-storage-plugins.json` in your `resources` folder.
* Put into the file the JSON-encoded version of your default configuration.

Or, if there is no good default, just omit this file. In this case, users will have to how to enter the JSON by hand in the Drill web console.

## JSON Serialization

Drill serializes your `GroupScan` and `SubScan` to JSON using the Jackson library. Jackson will serialize everything within your classes. If your classes include just simple types, then everything will work smoothly. However, if you include more complex types (such as your own classes, or references to Drill classes for schema or so on), then you may run into issues.

It turns out that `GroupScan` is deserialized in two ways. One is using Drill's logical plan deserializer which adds custom deserializers for some objects. The other is the `getPhysicalScan()` method in your plugin. The examples of that show using a "plain" `ObjectMapper` without the custom deserializers.

The result is that sometimes deserialization seems to work, other times it does not. As you get into custom storage plugins, you may find yourself also hitting some of these same issues. Not sure if this is the issue you are hitting at present, but it might shed some light.

So, if you use any of the custom types (such as `MajorType`), you need to add these deseralizers to your object mapper. See `PhysicalPlanReader` for where we set up the custom deserializers for the logical plan.

## `toString()` and EXPLAIN PLAN

Drill provides the `EXPLAIN PLAN FOR` syntax which shows the "logical plan" in a textual tree-like form. This form also appears in the Drill web console. Drill creates the plan by calling the `toString()` method on each object in the plan. The logical play shows your `GroupScan` class, so you must implement your `toString()` correctly.

The following is an example of a scan (the mock scan) as it appears in the physical plan:

```
03-03                        Scan(table=[[mock, employee_2400K]], 
  groupscan=[MockGroupScan [readEntries=[MockScanEntry [records=2400000, 
  columns=[MockColumn [name=empid_s17, type=MajorType [type=VARCHAR, mode=REQUIRED, precision=17]],
           MockColumn [name=dept_i, type=MajorType [type=INT, mode=REQUIRED, precision=10]]]]]]]) ...
```

The above is shown divided into multiple lines for presentation; your output should be on a single line.

Your implementation of `toString()` should:

* Format should be `[ClassName field=value, field=value, ...]`
* Show the actual class name: `getClass().getSimpleName()`
* Be careful when converting data structures to strings. Follow the same conventions for each such structure.

See the Mock storage plugin for some examples of how your `toString()` function should work.

## Parallelization

Drill is a distributed query engine. This means that the scan which your storage plugin generates operates in three "modes:"

* As a single logical scan (the `GroupScan`) in which a single node represents the full scan of the "table" (or data source) which your storage plugin represents. For example, for a classic HDFS scan, the group scan might represent the scan of an entire directory tree. A logical scan is assigned to a "major fragment" in your query, where major fragments are subsections of the entire query plan DAG up to exchanges.
* Multiple scan "segments", which are the actual scans done at runtime. Again in the HDFS case, there is one scan per block per file. So, if your directory contains five files (after any partition pruning), and each of those files is large enough to be stored in three blocks, then there will be 15 scan segments.
* Multiple scan "minor fragments" represented by the `SubScan`. Drill assigns your scan segments to the available execution "threads" (which Drill calls "minor fragments.") A "parallelizer" works out the association of segments to threads as represented by a list of scan segments assigned to each scan operator (called a `SubScan`.)

That is:

```
Table --> Logical Scan --> Scan Segments --> Scan Operator
          (GroupScan)                          (Sub Scan)
```

While this process is more-or-less easy to understand at this level, the actual implementation is very complex. While Drill provides classes for the logical scan (`GroupScan`) and the scan operator (`SubScan`), Drill provides no structure for the scan segments: that bit of logic is unique to each storage plugin.

This, then, is the challenge: how should you represent your scan segments, and how to you tell Drill how to parallelize your segments into scan operators?

### The Group Scan and Scan Segments

Earlier sections introduced the group scan, but glossed over the scan segment issue. If your storage plugin is simple (such as a single REST call), then there is a 1:1 correspondence between group scans and sub scans. However, if you can parallelize (partition) your scan, then you must work out how to split a logical scan into multiple scan segments. Drill's code mostly focuses on how that is done with HDFS and Parquet.

The first step is to work out what drives scan segments. For a REST call, say, we might be able to split a call for *x** records into **n** calls of **x/n** records each. For example, suppose we are querying a time-series system for a time range from 1PM to 2PM. We might be able to split this into four scan segments, each of which queries a 15-minute period: 1-1:15 PM, 1:15-1:30PM, 1:30-1:45PM and 1:45-2PM.

Typically you use "filter push-down" to figure out these partitions:

```
SELECT * FROM myPlugin.timeSeries
WHERE eventTime BETWEEN '2019-11-15 13:00:00' AND '2019-11-15 14:00:00'
```

You use the `WHERE` clause filter to identify the time range, then use plugin-specific logic to understand that, say, `eventTime` is a partition column, and to work out the partitions. For file-based storage, the directory structure drives partitions. For external systems, the partitioning is likely to be very specific to that system.

In any case, you create some kind of data structure, in your `GroupScan` that identifies the number of scan segments you can create, and gather the information needed to generate those segments.

### Parallelization

Parallelization in Drill can appear to be "black magic": it is extremely complicated and is designed primarily for partitioned file structures on HDFS. There is no simple "parallelization strategy" that you implement. Instead, you offer a series of (often opaque) suggestions so Drill can do its thing.

#### Parallelization Width

The step is to create scan statistics ("stats"):

* Override `GroupScan.getScanStats()` to provide (most of) the scan stats.
* Override `GroupScan.getMinParallelizationWidth()` and `GroupScan.getMinParallelizationWidth()` to set the bounds on possible (execution) parallelization: the number of `SubScan` operators that can be created. (Note that these method describe limits on minor fragments; not on your scan segments.) Typically, the minimum is 1 and the maximum is the number of scan segments your group scan can produce.

As it turns out, Drill combines the above three calls to create a final, complete set of scan stats. (See `StatsCollector`.)

#### Node Affinity

Drill runs as a distributed collection of nodes. Some scans have a preference about which node should run each scan segment. If, for example, your scan connects to a distributed database, you may wish to structure our scan segments to hit data one one node, run a Drillbit on that node, and tell Drill to run the scan segment on the same node as the data. In the HDFS, case, we want to run the scan on the HDFS node that contains the data block we wish to scan. This process is called "node affinity." In other cases (such as the REST example), we have no preference which node runs the scan segment.

Affinity comes in three forms:

* Hard: the scan *must* run on a given node.
* Soft: the scan *should* run on a given node, but can run elsewhere (at, perhaps, a hit to performance.)
* None: the can can run anywhere.

Affinity, if provided by `getOperatorAffinity()` and `getDistributionAffinity()` (if the `GroupScan` implements `HasAffinity`) are added to the base operator stats.

Affinity is a complex topic which we'll skip for now, instead focusing on the broader question: how do distribution if we have no affinity.

#### Translating Scan Segments to Sub Scans

We've told Drill we can run up to **n** sub scans. Drill will figure out the actual number of minor fragments, say **m**. How do we learn that so we can pack our **n** scan segments into the **m** sub scans?

#### WIP: Flow notes

TODO: How to drive/learn the number of minor fragments?

* Request for stats occurs before fragment width is know.
* Major fragment decisions decide exchanges, which decides opportunities for parallelism. Seems that by the time the parallelizer is called, whole query is in one fragment.
* Planner will remove exchanges, and force single thread, if `getMinParallelizationWidth()` == 1. So, even if the scan can handle a single fragment, it should return larger.
* `getSpecificScan()` is called during materialization, after parallelization is done. Decision on number of fragments has been set.

Trick is that the planner proceeds in multiple phases. Using physical rules occurs too late to affect parallelization. Planning phases as seen in the plugin:

* DIRECTORY_PRUNING
* LOGICAL (creates the Group scan)
* PARTITION_PRUNING
* JOIN_PLANNING
* ROWKEYJOIN_CONVERSION
* SUM_CONVERSION
* PHYSICAL (where decision about exchange is made)

### The Scan Operator

The `SubScan` class is the scan operator definition: the data structure sent from the planner to each Drillbit for execution. Drill asks you to create a separate `SubScan` for each minor fragment (thread of execution). Each will contain one or more of your scan segments.

This means that your `SubScan` must hold a *list* of scan segments. For example, for a file-based scan, each holds a list of file/block pairs (called `FileWork` items). In the time-series REST example, each segment may identify the REST parameters for that scan range.

Then, your scan operator implementation creates a list of readers: one for each scan segment. The scan operator will run each of your readers at run-time.
