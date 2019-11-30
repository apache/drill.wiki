## Existing Abstractions

Containers

* `DrillBuf` - Semi-typed, physical direct-memory representation of a column.
* `ValueVector` - Typed collection of column values.
* `VectorAccessible` - Iterator over a set of vectors.
* `VectorContainer` - Vectors plus `BatchSchema` plus SV mode
* `RecordBatch` - Container plus SVs plus all of the operator machinery
* `RowSet` and subclasses - Generalized wrapper around a set of vectors
* `BatchAccessor` - Subset of `RecordBatch` methods for accessing a batch & SVs.

Accessors

* `ValueVector.Mutator`, `Accessor` - Low level per-vector access.
* `ComplexWriter`, `ComplexReader` - Older JSON-like accessors.
* `ColumnWriter`, `ColumnReader` - Newer accessors.
* Generated code - Directly manipulates value vectors

Metadata

* `MaterializedField` - Description of a vector (and its children)
* `BatchSchema` - List of `MaterializedField` in no specific order
* `ColumnMetadata` - Enriched alternatie to `MaterializedField`
* `TupleMetadta` - Enriched form of `BatchSchema` (and schema for a map)

Operators

* `RecordBatch` - Combination of a batch of vectors plus a Volcano iterator

## Desired Abstractions

* Column schema - Description of one column,
* Tuple schema - Description of a set of columns: indexed by name and position.
* Value vector - Opaque (to clients) storage of column data
* Vector bundle - Collection of vectors, indexed by name (slow) or position.
* Column accessors - Read/write access to a bundle of vectors
* Record set - Vector bundle plus a record count and schema.
* Record batch - Record set plus possible SV
* Operator - Follows Volcano protocol, provides an output record batch

## Challenges

* Cannot change the client API: must return existing vector, metadata structures to existing JDBC, C++ clients.
* An a-priori schema can include children; a vector-description schema should not duplicate vector structure.
* Required stickiness of vectors: two operators share pointers to vectors, but becomes awkward for scan, merge batches.

External APIs that must not change:

* Serialized form of batches: data, metadata
* Protobuf form of metadata

## Strategy

Leave existing structures alone: wrap them in new ones. Gradually migrate operators. Then, remove old abstractions (which, at that point, are just shims on top of the new ones.)

Gradually migrate all vector access to accessors, to allow eventual evolution of underlying physical storage.

## Steps

* Refactor readers/writers per the `svr-exp3` code
  * Readers & writers work with vector bundles
  * Builders convert multiple vector structures to a bundle internally
* `ColumnMetadata` wrapper around a `MaterializedField`
* `TupleMetadata` wrapper around a `BatchSchema`
* `VectorBundle` to hold a set of vectors
  * In operators which use ad-hoc structures, replace with the `VectorBundle`
  * `VectorBundle` wrapper around a `VectorAccessible` or `VectorContainer`
  * In operators which work with a `VectorContainer`, change to use `VectorBundle` instead