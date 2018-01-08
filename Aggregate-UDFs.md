Drill allows two types of UDFs: simple (per-row) and aggregate (per-group.) Thus far we've discussed simple functions. Let's now turn our attention to aggregates.

## Declare the Aggregate Function

Let's start with a simple average function. (Drill provides one, but we'll create one anyway since we'll later expand it to be a weighted average.)

First, declare the function similar to what we've seen before:

```
public class WeightedAverageImpl {

  @FunctionTemplate(
      name = "myAvg",
      scope = FunctionScope.POINT_AGGREGATE,
      nulls = NullHandling.INTERNAL)

  public static class MyAvgFunc implements DrillAggFunc {

    @Param NullableFloat8Holder input;
    @Output Float8Holder output;

    @Override
    public void setup() { }

    @Override
    public void reset() { }

    @Override
    public void add() { }

    @Override
    public void output() { }
  }
```

The declaration is a bit different than a simple function. Aggregate functions:

* Are defined by the setting `scope = FunctionScope.POINT_AGGREGATE`.
* Implement `DrillAggFunc`.
* *Must* do their own null handling, so we must use `nulls = NullHandling.INTERNAL`.
* Presumably must use nullable input parameters.

## Aggregate Methods

As we can see from the above, Drill requires that we provide four methods:

* `setup()` is similar to a simple function: it is a one-time operation called at the start of each batch (or schema.)
* `reset()` is called before the start of each new group. It is where we reset our per-group variables.
* `add()` is the equivalent of the simple function `eval()`: it is called once per row with the values of the input parameters filled in.
* `output()` is called at the end of the group. Here we set the output value into our `@Output` value.
