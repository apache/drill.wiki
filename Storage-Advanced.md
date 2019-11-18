# Advanced Storage Plugin Topics

As you move beyond the basics of your storage plugin, you will run into a number of additional topics. Don't worry about these at first (to keep things simple).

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