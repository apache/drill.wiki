The column readers implement the patterns described in the [[Column Accessors|BH Column Accessors]] section. Here we look at the specific details of the readers.

## Construction

At present, the implementation provides only a per-batch reader (the `RowSetReader`). To construct a reader, we start with an existing batch (in the form of a row set.) We then do a recursive walk of the vectors, starting with the vector container. We examine each column, determine its category (map, scalar, union, etc.) and then build each column accordingly. Maps, unions, lists and repeated lists are containers: they contain other columns. So, we continue the recursive descent though these containers into their columns. The recursion stops when we hit a leaf (a possibly repeated scalar.)

Then, on the way back up the call stack, we assemble container readers using the child readers. We continue up until we build the tuple reader for the whole row.

As if this process were not complex enough, we have to do the work twice: once for a single batch, and a second way for a hyper batch. In a single batch, we can just inspect each vector directly to find the children. In a hyper batch, we have to make one pass over the batches to build up a combined schema (especially needed for unions), then a second pass to use the metadata to build the readers.

* Single Batch: [`model.single.BaseReaderBuilder`](https://github.com/paul-rogers/drill/blob/RowSetRev3/exec/java-exec/src/main/java/org/apache/drill/exec/physical/rowSet/model/single/BaseReaderBuilder.java)
* Hyper Batch: [`model.hyper.BaseReaderBuilder`](https://github.com/paul-rogers/drill/blob/RowSetRev3/exec/java-exec/src/main/java/org/apache/drill/exec/physical/rowSet/model/hyper/BaseReaderBuilder.java)

Scalar readers are generated (see below). The template also generates a class to create a scalar reader given a type. The leaf reader builder methods call these generated methods. Then, to build up higher-level methods, we use composition to, say, build up a scalar array from an array (which handles the offset vector) and a scalar reader (to read each value.) A considerable amount of code goes into glueing the bits together.

## Reader Index

The reader must handle three distinct forms of indexing:

* Direct (position x in the reader corresponds to row x in each vector)
* Indirect (using an SV2: position x in the reader maps to sv2[x] in the vector)
* Hyper: (using an SV4: position x in the reader corresponds to sv4[x].offset in batch sv4[x].batch of the hyper vector)

The [`ColumnReaderIndex`](https://github.com/paul-rogers/drill/blob/RowSetRev3/exec/vector/src/main/java/org/apache/drill/exec/vector/accessor/ColumnReaderIndex.java) interface defines the common protocol; implementations exist to handle each case. The result is that reader code is ignorant of indirection: it simply asks the index which batch and offset to read.

## HyperVectors and the Vector Accessor

Readers would be quite simple if they worked only with a single batch. But, hyper vectors (hyper batches) add a large amount of complexity. A hyper batch is an abstraction that makes a collection of batches look like a single batch. That is, we start with a stack of batches:

```
+---------+
| Batch 1 |
|---------|
| Batch 2 |
|---------|
|   ...   |
|---------|
| Batch N |
+---------+
```

That is pretty simple. But, we want to work with these not as an array of batches, each with its list of columns, but rather as a list of columns, each associated with multiple batches.

```
Hyper Batch
+-------------------+
|   a     b     c   |
| +---+ +---+ +---+ |
| | 1 | | a | | x | | Batch 1
| | . | | . | | . | |
|- - - - - - - - - -|
| | 8 | | c | | z | | Batch 2
| | . | | . | | . | |
|- - - - - - - - - -|
| | 3 | | e | | w | | Batch 3
| | . | | . | | . | |
| +---+ +---+ +---+ |
+-------------------+
```

The diagram (attempts to) show that the hyper batch has three vectors: a, b, and c. All rows from all batches logically appear in each column, though each column is physically defined by a separate vector for each batch. (Yes, very complex. Plus, it is not entirely clear that this complexity will still be needed once operators migrate to the new mechanism. Something to keep in mind.)

From the application's perspective, it just iterates over rows and asks for values. The reader must jump from one batch to another; find the right column, get the offset within that batch, and return the value.

Hyper vectors make use of something called the `VectorWrapper` which is of two kinds: simple or hyper. (If you've ever wondered why getting a vector from a `VectorContainer` gives you a `VectorWrapper`, now you know.)

The vector wrapper is the "glue" that splices together a hyper vector from a set of normal vectors: it glues them end-to-end.

So, to access a top-level vector, we first get the column (column "c" above, say), then we go down to the 3rd entry (say) and get that vector.

The SV4 provides two fields: the batch (index within the `VectorWrapper` and) offset (position within the vector.) (In practice, these "fields" are packed into a single `int`, hence all the strange shifting in generated code.) In the reader, the reader index takes care of splitting the two fields.

### Nested Vectors and the Access Path

The story told thus far, while it has some complexity, is not too bad:

* Look up column c
* Look up vector for batch b
* Get the value from offset x

What happens when we have complex types? Say we have a map, a union, a map of unions, a map of maps, and so on. The vector wrapper concept exists only at the top level of a row; it would be far too complex to push the representation down into maps. (In fact, it is too complex to even do this at the top level; that's why we can drop this complexity after moving to readers.)

For a nested vector, the pattern is extended to:

* Look up column c
* Look up vector for batch b
* Get the vector for map member m1
* If the map is nested, get the vector for map member m2
* At the leaf, get the value from offset x

In a single batch, we can work out the navigation paths at build time: each reader can directly hold onto the vector that it reads.

For top-level readers, each reader can hold onto the vector wrapper, and use the batch index to access the right vector.

But, for nested vectors, we have to walk the access path *for every value*. Obviously this is quite slow. (It will lead to a vast slowdown as the depth gets greater in operators that use hyper vectors, such as sort.)

### Vector Accessors

The reader implements the access path concept using a vector accessor. Vector accessors nest.

* At the top level, the vector accessor handles the vector wrapper indexing.
* At nested levels, the vector accessor takes a parent, specifies the child to access, and looks up that child.

To make the single and hyper cases consistent, a single-batch vector accessor simply holds onto the target vector, no per-access navigation needed.

## Generated Scalar Readers



## Nullable Scalar Reader

## Array Reader

## Tuple Reader

## Example Usage

## Futures
