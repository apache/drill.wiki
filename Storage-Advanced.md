# Advanced Storage Plugin Topics

## JSON Serialization

## ToString and EXPLAIN PLAN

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