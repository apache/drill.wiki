# Create a Storage Plugin Filter Push-Down

Suppose you are given a query such as the following:

```
SELECT a, b, c FROM example.myTable WHERE a = 10 AND myudf(b, 3) = 'foo'
```

Here, `myudf` is a user-defined function (UDF) known only to Drill.

Let's also assume that our data source can handle simple equality clauses. Perhaps we have a partitioned directory structure:

```
myTable
|- a=1
|- a=2
...
|- a=10
```

If so, then we can restrict our scan to just the `a=10` subdirectory.

Or, perhaps we are using a data source such as JDBC where we can "push" part of the WHERE clause to the data source.

In either case, we want to do three things:

* Capture the simple equality clause, `a = 10` so that our storage plugin can handle it, while leaving the Drill-specific predicate, `myudf(b, 3) = 'foo'`, for Drill to execute.
* Rewrite the query to remove the pushed-down predicates:

```
SELECT a, b, c FROM example.myTable WHERE myudf(b, 3) = 'foo'
```

* Execute logic to implement the predicate so that the query returns the same result as if Drill were to execute the same query (but, presumably, do so faster because we do not ship unneeded data to Drill.)

## Basics: CNF

Database theory speaks of "conjunctive normal form" (CNF) which is just a fancy way of describing a set of conditions joined by `AND`:

```
a = 10 AND myudf(b, 3) = 'foo'
```

CNF is important because conditions can be applied independently. The following are equivalent:

```
SELECT a, b, c FROM example.myTable WHERE a = 10 AND myudf(b, 3) = 'foo'
SELECT a, b, c FROM (
  SELECT a, b, c FROM example.myTable WHERE a = 10)
  WHERE myudf(b, 3) = 'foo'
```

Note that the above is *not* true if our `WHERE` clause contains top-level OR statements:

```
SELECT a, b, c FROM example.myTable WHERE a = 10 OR myudf(b, 3) = 'foo'
```

The conclusion is that we can push filter predicates into our storage plugin if they appear anywhere in a top-level `AND` clause, but not if they appear in an `OR` clause.

Calcite presents the `WHERE` clause to us as a parse tree, so we can handle the following:


```
SELECT a, b, c FROM example.myTable WHERE a = 10 AND myudf(b, 3) = 'foo' AND c = 30
```

Which Calcite renders into a binary tree of expressions:

```
expression(AND)
  - a = 10
  - expression(AND)
    - myudf(b, 3) = 'foo'
    - c = 30
```

So, our goal is to walk the tree, find all the conjunctive terms, decide which we can rewrite, and create a new tree that includes all the terms we cannot rewrite (which could be the entire tree, part of the tree, or nothing.)

## References

* [How to push down project/filter/aggregation to TableScan in Calcite](http://mail-archives.apache.org/mod_mbox/calcite-dev/201610.mbox/%3C96745466-0BFB-49B4-8396-70A992CAE0D1@apache.org%3E)
* [Cassandra rewrite rule example](https://github.com/apache/calcite/blob/master/cassandra/src/main/java/org/apache/calcite/adapter/cassandra/CassandraRules.java)