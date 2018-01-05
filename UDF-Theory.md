Drill is designed for blinding speed. The original architects chose very sophisticated and complex mechanisms that, they believed, would provide every extra ounce of performance. UDFs are no exception.

## Code Generation

It well known in the database community that optimal performance is attained when generating the code needed to run a query. Some tools generate the entire query. (Hive is one.) Others generate significant parts of the code for each relational operator (several commercial engines do this.)

Drill follows this pattern and divides query execution into two parts:

* The boilerplate code common to all queries.
* The expression and other code unique to each query.

Suppose we want execute this query:

```
SELECT a, b + c AS d FROM `foo.json`
```

Drill will create a scan operator to fetch the data, a project operator to perform the calculation, and a screen operator to send the results to the client. (There may be others, such as exchanges, but we'll skip over those here.) In fact, you can easily see the structure in the query profile portion of the Drill web console.

The scan operator is generally interpreted (it uses only boilerplate code.) But, the Drill must compute `b + c`, which is just one of millions of possible expressions. Interpretation is too slow. So, Drill generates Java code to perform the computation. Specifically, Drill generates the code in the project operator. (That is, we *project* a new column `d` to hold the value of `b + c`.)

## The Generated Code

Let's now focus in on the `b + c AS d` expression. Suppose we were to write code to do this work. What would we have to do? Let's start by remembering that Drill stores values as columns in a structure called a [value vector](http://drill.apache.org/docs/value-vectors/). If we simplify quite a bit, value vectors permit two operations:

* Read values from an existing vector.
* Write value to a new vector.

In our project code, we must read values from the existing `b` and `c` vectors, then write their sum to the `d` vector which the project operator creates. Vectors are indexed by the row index within a batch. So, we might think we can simply write:

```
d.set(rowIndex, b.get(rowIndex) + c.get(rowIndex))
```

If only it were that simple! Drill must deal with a large amount of complexity and quite a few special cases. Let's list some:

* Values may be nullable, so we have to consider how to handle nulls.
* The proposed code works for simple Java primitives, but not so well for things like strings.
* Calculations can be much more involved than the simple example above.

Let's tackle these one-by-one.

## Null Handling

Drill is a schema-free query engine, which means that each data file may have a different schema. In our query, one file might have columns `a` and `b`, but not `c` (perhaps `c` was added later, so older files don't contain it.) However, internally, Drill is strongly typed: Drill imposes a strict schema on data once it is in value vectors. Since Drill cannot predict the future, it does not know if new columns will appear (in, say, a JSON file, or in later files in the same scan.) So, Drill tends to prefer to use nullable types for most values. (In Drill's internal terminology, a nullable type is called the "`OPTIONAL` data mode".)

This means we must add logic to our simple example to handle nulls. A very common rule is: "if any input value is null, then the output is also null." This makes sense for addition: `10 + NULL = NULL`. So, we have to add the required null handling:

```
if (b.isNull(rowIndex) || c.isNull(rowIndex)) {
  d.setNull(rowIndex);
} else {
  d.set(rowIndex, b.get(rowIndex) + c.get(rowIndex));
}
```





