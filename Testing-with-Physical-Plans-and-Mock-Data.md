# Testing with Physical Plans and Mock Data

Drill processes SQL in a series of steps that result in a physical plan sent to each Drillbit for execution. Early in Drill's development the system consisted of operators, but did not yet provide the SQL parser we have today. To test operators, developers created physical plans as input to test cases. Though later tests often focused on SQL, the physical plan approach is still very valuable when the goal is to exercise specific features of operators or the fragment hierarchy as it gives us fine control over the precise test setup.

In addition, it turns out that Drill provides a very basic test data generator in the form of a mock scanner that allows a test to generate a large amount of test data without actually having a large file.

Both topics are explained here.

## Using Physical Plans

Physical plans are a JSON representation of a series of operators to be run within one or more fragments. For testing we most often consider a single fragment (or maybe two for testing the network communication operators. Here is an [example plan](https://github.com/apache/drill/blob/master/exec/java-exec/src/test/resources/xsort/oom_sort_test.json) for testing the external sort. A single operator (external sort in this case) looks like this:

```
        {
            @id:4,
            child: 3,
            pop:"external-sort",
            orderings: [
              {expr: "blue", order : "DESC"}
            ],
            initialAllocation: 1000000,
            maxAllocation: 30000000
        },
```

There are two ways to get a physical plan (short of writing it from scratch):

* Modify an existing test plan to suit your specific needs.
* Capture the physical plan created for an SQL query and modify it as needed.

## Using the Mock Scanner

## Test Framework for Physical Plans

