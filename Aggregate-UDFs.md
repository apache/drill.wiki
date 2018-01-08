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

## Working Variables

In simple UDFs, we use the `@Workspace` annotation for fields that are neither parameters or output. Drill allows variables of any time in simple functions. But (for reasons known only to Drill), workspace variables in aggregate functions *must* be holders. For an average, we need a count and a sum:

```
    @Workspace Float8Holder sum;
    @Workspace IntHolder count;
```

Some items to note:

* Workspace variables must be holders.
* Drill's code generation will create the holder objects and assign them to our variables.
* It is impossible to use working variables other than holders. (Though, it may be possible to use an `ObjectHolder` which can reference a Java object to work around this restriction.)

## Implement the Aggregate Methods

We can now fill in the straightforward implementation of our average function:

```
    @Override
    public void setup() { }

    @Override
    public void reset() {
      sum.value = 0;
      count.value = 0;
    }

    @Override
    public void add() {
      if (input.isSet == 1) {
        count.value++;
        sum.value += input.value;
      }
    }

    @Override
    public void output() {
      if (count.value == 0) {
        output.value = 0;
      } else {
        output.value = sum.value / count.value;
      }
    }
```

Some things to note:

* No setup is needed.
* We never create any of the holders (even for workspace variables): Drill does that for us.
* We reset our working variables to 0 in `reset()` at the start of each group.
* We use the `value` field of holders in place of simple Java primitive variables.
* We implement the common convention that null values are ignored for averages.
* Since we ignore nulls, we may have a zero count. In this case, we define the average to be 0. (We could define a nullable output and set the average to null if we preferred.)

