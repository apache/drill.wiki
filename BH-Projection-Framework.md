Drill provides a Project operator to handle the common projection tasks:

* Remove an unused column
* Rename a column
* Promote a column from inside an array or map to top level.
* Reorder columns.
* Create a new column as an expression of existing columns and constants.

Originally, readers load all columns, then the Project operator removed those not needed. The team quickly realized that a performance improvement can be had by asking the reader to omit unprojected columns. As a result, each reader has implemented projection-pushdown its own way. The projection framework provides a common scan projection-pushdown framework so that we can test it once and use it everywhere. The projection framework is coupled with the result set loader to form the overall scan framework.

## Projection in Scan

## Types of Projection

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
