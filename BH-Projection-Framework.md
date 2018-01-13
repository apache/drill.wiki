Drill provides a Project operator to handle the common projection tasks:

* Remove an unused column
* Rename a column
* Promote a column from inside an array or map to top level.
* Reorder columns.
* Create a new column as an expression of existing columns and constants.

Originally, readers load all columns, then the Project operator removed those not needed. The team quickly realized that a performance improvement can be had by asking the reader to omit unprojected columns. As a result, each reader has implemented projection-pushdown its own way. The projection framework provides a common scan projection-pushdown framework so that we can test it once and use it everywhere. The projection framework is coupled with the result set loader to form the overall scan framework.

## Projection in Scan

Projection in a scan (AKA "projection push down") must handle several key tasks:

* Parse the project list in the physical plan (provided as a list of `SchemaPath` elements)
* If the projection is a wildcard ("*", AKA "star query"), create the scan output based on the schema of the data source
* If the projection is explicit (a list of columns), create the scan output based on that list, making up null columns as necessary
* Handle file metadata (AKA "implicit") columns: file name, file path, dirx, and so on.

Projection provides information for other parts of the scan:

* The list of desired columns for the reader.
* The list of null columns for the null column builder.
* The list of file metadata columns for the file metadata builder.

### Building the Output

We've noted three groups of columns: "table" columns, null columns and file metadata columns. The scan framework builds these separately. (Each reader need not worry about the null and file metadata columns: there is only one right way to create them.) Suppose we have the following query:

```
SELECT a, b, dir0, filename, c, d
```

Suppose that the table can provides columns (c, e, a). Columns (dir0, filename) are file metadata columns. This means that columns (b, d) are null. We create the three groups. Then, we must project them into the output in the order specified by the query:

```
   Table                              Output
+----------+                      +----------+
| c        |-----+  +------------>| a        |
| e        | X   |  |  +--------->| b        |
| a        |--------+  |  +------>| dir      |
+----------+     |     |  | +---->| filename |
File Metadata    +-----|--|-|---->| c        |
+----------+           |  | |  +->| d        |
| filename |-----------|--|-+  |  +----------+
| dir0     |-----------|--+    |
+----------+           |       |
   Nulls               |       |
+----------+           |       |
| b        |-----------+       |
| d        |-------------------+
+----------+
```

Logically, this is just a map of (source, source offset) pairs ordered by output columns. (But, the above picture is more impressive than a list of numbers...)

## Types of Projection

Projection would be moderately challenging if we only had to handle top-level columns. Implement the mapping descried above, and we'd be done. But, Drill is far more powerful. Drill uses JSON as its native data model. This means we must deal with maps, arrays, lists and unions.

Drill allows the following kinds of column expressions in the `SELECT` clause:

* Simple column: `c`
* Array element: `c[2]`
* Map member: `m.c`
* Combinations of the above: `m1.m2.c[3]`

The simple column is handled via the mapping described above.

### Array Projection

Array elements are handled in two steps. A query can request any number of elements: `c[2], c[4], c[0]`. The scan operator either reads column `c` or not. So, the scan operator coalescences the array indexes into a single column projection, with an associated set of indexes: `c[0, 2, 4]`. The reader can decide to read only the specific elements (as in the CSV reader) or read all elements.

The project operator will then remove the unwanted elements. It does this by applying a seemingly odd rule: naming a array index implicitly creates a top-level column that contains that element. Thus, while the scanner may read array `c`, populated with all (or just the three) array elements, the project operator creates three distinct top-level columns, then discards the array. So:

```
Query:            SELECT c[2], c[4], c[0] ...
Scan Project:     c[0, 2, 4]
Reader:           c["fred", "", "barney", "", "wilma"]
Project operator: EXPR$0: "fred", EXPR$1: "barney", EXPR$2: "wilma"
```

While this makes sense from a SQL perspective, it seems it would be kind of nice to be able to ask for array elements while leaving them in their array structure. (This will be clearer for maps below.)

In any event, the job of the scan project framework is simply to tell the reader that:

* Column "c" is wanted.
* Column "c" must be an array.
* If the reader can help, we only need elements (0, 2, 4).

### Map Projection

Drill also allows the user to select specific map elements. Again, Drill maps these to top-level columns.

Suppose we have the project list `m.a, m.b, m.c.d`. The projection mechanism parses these into a column reference tree that has one entry per map column. The result is: `m(a, b, c(d))`.

Readers such as JSON and Parquet support maps ("objects" in JSON, structures in Parquet.) Here, it is important to remember how Drill implements "maps." If you are a Java, Python or JSON developer, you may read "map" as "a hash table of name/value pairs in which each map can have a distinct set of keys." Drill, however, implements maps more as structs in Impala or Hive: "a nested tuple in which each row has the same set of struct members." So, when you see the Drill "map" type, think "struct" instead.

A reader generally reads rows and structs recursively. Projection anticipates this by representing the projection list for a row in exactly the same way as a projection list for a map. So, a reader can, say, identify that columns `x, m` are projected at the root (row) level. Then, the reader can learn that, within map `m`, columns `a, b, c` are projected. And so on.

This reasoning shows that, when structs (maps) are involved, projection in the scan is worked out recursively with each row/map level applying the same rules. This is why the project mechanism parses maps into a tree.

Readers can elect to read only the projected map members, or all map members and let Drill discard the unwanted ones. (The result set loader does the "discard" step by creating dummy writers for unwanted map members. This means that, in the result set loader, projection and dummy writers also form a recursive tree.)

As with arrays, the Project operator moves referenced map members to the top level.

This seems even more of a bug than a feature when considering maps. Suppose we have this structure:

```
{ customer_id: 10,
  name: "bob",
  ship_addr: {
    street: "1234 Maple St.",
    city: "Centerville",
    zip: 12345 }
  bill_addr: {
    street: "9999 Nine Pines Way",
    city: "Vacas Muertes",
    zip: 12543 }
  }
```

Suppose I ask for the name and `bill_addr:

```
SELECT name, bill_addr FROM ...
```

I will get a `VarChar` and a `Map`.

Suppose I just want to know the city and zip from the billing address:

```
SELECT name, bill_addr.city, bill_addr.zip FROM ...
```

I might expect to get a map, `bill_addr` with just two fields. What I actually get are three top-level fields: `name, EXPR$0, EXPR$`. This seems awkward: I can either get the entire map, or I blow up the map and get top-level columns.

In any event, we can now show the map projection lifecycle as we did for arrays:

```
Query:            SELECT a, m.b, m.c ...
Scan Project:     a, m(b, c)
Reader:           "fred", {b: "123 Main St.", c: 12345}
Project operator: a: "fred", EXPR$0: "123 Main St.", EXPR$1: 12345
```

But, the following is the handling for maps as a whole:

```
Query:            SELECT a, m ...
Scan Project:     a, m
Reader:           "fred", {b: "123 Main St.", c: 12345}
Project operator: a: "fred", m{b: "123 Main St.", c: 12345}
```

Everything said about top-level columns applies in maps as well. Thus, if `m.d` is a column that does not exist in the table, the scan operator must create a null column and splice it into the map (so that the Project operator can then promote it to top level.) Map entries can also be other maps or columns.

Bottom line: projection must be recursive.

### Column Kind Validation

We noted that Drill has three column projection formats:

* Simple column: `c`
* Array element: `c[2]`
* Map member: `m.c`

A reader should validate that the table column is actually of the same "kind" as the projected column:

* Simple column: Any Drill type.
* Array element: Must be a repeated Drill type, a list or a repeated list.
* Map member: The parent column must be a map or repeated map.

Most readers do not presently do this validation as it is, frankly, somewhat obscure. If the reader simply asks for the name of projected column `m.c[3]`, it will learn it is `m`, and can match an `INT` (say) of that name.

The new projection mechanism does, in fact, do the above validation as part of the projection process.

## Table (Reader) Projection

## Null Column Handling

## File Metadata (AKA "Implicit") Columns

## Specialized Projection

* CSV
* Files

## Column Reordering

### Arrays

### Maps

## Vector Persistence

## "Schema Smoothing"

## Components

### SchemaPath Parsing

### Wildcard Expansion

### Explicit Projection Resolution