Drill's [value vectors](http://drill.apache.org/docs/value-vectors/) are at the core of the Drill execution engine. Vectors are of multiple types:

* Non-nullable fixed-width vectors: a simple array of values ![Simple Value Vector](http://drill.apache.org/docs/img/value1.png)
* Nullable, fixed-width vectors: a combination of a two fixed width vectors: one for the data, another for the "null bits" (really, the is-set bit: the value is 1 if set, 0 if null.) ![Nullable Fixed-width Vector](http://drill.apache.org/docs/img/value2.png) (note that, in actual practice, the is-set flags are bytes, not bits.)
* Non-nullable variable-width vectors: a combination of two vectors: a buffer that contains variable-size chunks of data, along with an offset vector that points to the start of each data value: ![Variable-Width Vector](http://drill.apache.org/docs/img/value4.png)
* Nullable variable-width vectors: a combination of two vectors (one of which itself contains two vectors): an is-set vector and a variable-width vector.
* Fixed-width array (AKA "repeated"): a combination of a fixed-width vector and an offset vector. The array works just like a variable-width vector. (Repeated values cannot be null.)
* Tuple (top-level record or a Drill "Map" (which is actually a struct)): an unordered collection of named vectors.
* Repeated list: An array of arrays; a nested collection of multiple offset vectors on top of a data vector.
* Union type: An unordered collection of vectors keyed by type, with "0-or-1 hot" semantics.

Vectors combine to form a *record batch* a collection of vectors, each of which contains values for the same number of rows.

When reading values, Drill can work with a single batch or multiple batches using one of three kinds of indirection:

* Direct: Read values from the record batch in order.
* Single-batch indirection: Uses an "SV2" selection vector to reorder records within a batch, such as the result of sorting the batch. ![Selection Vector](http://drill.apache.org/docs/img/value6.png)
* Multiple-batch indirection: Uses an "SV4" selection vector to reorder records across multiple batches, again perhaps as the result of a multi-batch sort.

Without the enhanced vector framework (EVF), when you write code that writes to, or reads from, vectors, you must take care to handle all the above cases. With the EVF, you use a simple JSON-like interface to read or write data, and the framework handles the details of each kind of vector.

The EVF is designed to automatically manage all of the cases above so that you can focus on your task: doing something useful to write data into vectors, read data from vectors or both. For example, when writing a scan operator, you will write data into vectors. (This is an unfortunate aspect of Drill terminology: scan operators read data and write vectors.) If you write a client, you will just read data. If you write an internal operator, you will both read and write data.

_Thanks to the Drill documentation team for the images!_