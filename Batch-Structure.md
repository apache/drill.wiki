## Existing Abstractions

Containers

* `DrillBuf` - Semi-typed, physical direct-memory representation of a column.
* `ValueVector` - Typed collection of column values.
* `VectorAccessible` - Iterator over a set of vectors.
* `VectorContainer` - Vectors plus `BatchSchema` plus SV mode
* `RecordBatch` - Container plus SVs plus all of the operator machinery
* `WritableBatch` - "Specialized version of record batch that can moves out buffers and preps them for writing."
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
* `ColumnMetadata` - Enriched alternative to `MaterializedField`
* `TupleMetadta` - Enriched form of `BatchSchema` (and schema for a map)
* `SerializedField` - Protobuf column description for RPC
* `RecordBatchDef` - Protobuf batch definition for RPC

Operators

* `RecordBatch` - Combination of a batch of vectors plus a Volcano iterator. Is a `VectorAccessible`.
* `OperatorRecordBatch` - Wrapper around newer, simpler operator structure to look like a `RecordBatch`
* `OperatorExec` - Interface for the "guts" of an operator.
* ?? - Shim around a `RecordBatch` to make it look like a `OperatorExec`

## Desired Abstractions

* Column schema - Description of one column,
* Tuple schema - Description of a set of columns: indexed by name and position.
* Column vector - Opaque (to clients) storage of column data
* Column bundle - Collection of vectors, indexed by name (slow) or position.
* Column accessors - Read/write access to a bundle of vectors
* Record set - Vector bundle plus a record count and schema.
* Record batch - Record set plus possible SV
* Operator - Follows Volcano protocol, provides an output record batch

Rough structure:

```
Column vector o-- `ValueVector` o-- `DrillBuf`
                                o-- `Mutator`, `Accessor`
                                o-- `MaterializedField`
              o- `ColumnMetadata`

Column bundle o-- Column vector *
              o-- `TupleMetadata`
              o-- Row count

Column batch o-- Column bundle
             o-- Selection vector mode
             o-- Selection vector
```

Conversions:

```
Column vector --> `ColumnWriter`
              --> `ColumnReader`

Column bundle --> `RowSetWriter`
              --> `RowSetReader`

Column batch --> `RowSetReader` (with SV)
             --> `WritableBatch`
```

## Challenges

* Cannot change the client API: must return existing vector, metadata structures to existing JDBC, C++ clients.
* An a-priori schema can include children; a vector-description schema should not duplicate vector structure.
* Required stickiness of vectors: two operators share pointers to vectors, but becomes awkward for scan, merge batches.
* SV4 complexity: normal and hyper batches

External APIs that must not change:

* Serialized form of batches: data, metadata
* Protobuf form of metadata

## Strategy

Leave existing structures alone: wrap them in new ones. Gradually migrate operators. Then, remove old abstractions (which, at that point, are just shims on top of the new ones.)

Gradually migrate all vector access to accessors, to allow eventual evolution of underlying physical storage.

## Mapping

Very preliminary mapping:



| Current | Revised | Public API? | Notes |
| ------- | ------- | ----------- | ----- |
| `DrillBuf` | Same | Yes | Now holds buffer, not used for value read/write. |
| `ValueVector` | Same | Yes | Internally, value access is via accessors. |
| `ValueVector.` `Accessor`, `Mutator` | Same | Yes | Deprecated internally. |
| `MaterializedField` | Same | Yes | Deprecated internally in favor of `ColumnMetadata` |
| `ComplexWriter`, `ComplexReader` | `ColumnWriter`, `ColumnReader` | Partial | Exposed in UDF definition. |
| `VectorContainer` | `VectorBundle` | Check | |

## Steps

* Define vector bundle a internal helper abstraction
* Refactor readers/writers per the `svr-exp3` code
  * Readers & writers work with vector bundles
  * Builders convert multiple vector structures to a bundle internally
* Rationalize the BatchAccessor
  * Original purpose: interface for batch-related methods of `RecordBatch`
  * Has morphed into a way of holding, tracking batches. Revise?
* Remove SV4 from public API, use only internally
  * Copier handles SV4 cleanly
  * Remove old external sort
  * Managed sort does SVR internally so exposes SV2 or none
  * What other operators produce, consume SV4?
* Migrate to batch accessor
  * Add batch accessor to `RecordBatch` as wrapper around itself.
  * Extends to hold the container, SVs; `RecordBatch` methods defer to batch accessor
  * Gradually replace direct `RecordBatch` calls to calls to batch accessor
* `ColumnMetadata` wrapper around a `MaterializedField`
* `TupleMetadata` wrapper around a `BatchSchema`
* `VectorBundle` to hold a set of vectors
  * In operators which use ad-hoc structures, replace with the `VectorBundle`
  * `VectorBundle` wrapper around a `VectorAccessible` or `VectorContainer`
  * In operators which work with a `VectorContainer`, change to use `VectorBundle` instead
