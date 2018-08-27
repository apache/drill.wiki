# RowSet Abstraction for Apache Arrow

Over in the Apache Drill project, we developed some handy vector reader/writer abstractions. I wonder if they might be of interest to Apache Arrow.

## Memory and Accounting Challenges

Arrow grew out of the Java value vector code for Apache Drill. Since Arrow started, the Drill project has continued to refine Drill's original vector mechanisms. In particular, we created a "RowSet" layer that simplifies writing to, and reading from, vectors. This layer tackles a problem we found to be difficult otherwise: tight control of vector memory usage, which is vital for Drill as it runs many queries and "fragments" concurrently and must ensure each operates within its assigned memory budget.

For a number of reasons, when writing to vectors, we found it easy to control the number of rows, but hard to control the memory taken by the vectors. Drill is a general-purpose query engine that can query any kind of file. Suppose we read, say, 10K records into a "record batch" (a collection of vectors). How much memory is required? If each row is an integer, memory is small. But, if each row has 100 columns, and some contain large text fields, images, or arrays, then memory use can explode. Since Drill can read files without external metadata, we have no way to predict memory usage. Instead, Drill must monitor memory consumption as we read the data.

Drill supports structured types: structs (called "maps" in Drill), unions, and arrays. Arrays can be of scalars, structs, unions or other arrays. Structured types internally add null (AKA "is-set") and offset vectors. A large amount of accounting is needed to keep track of offsets when working with such types. Not only is this accounting tedious, the layers of offsets complicate naive attempts to manage overall memory use.

Further, Drill's off-heap memory manager can encounter fragmentation if individual vectors grow beyond 16 MB in size. Until recently, just as we had no simple way to limit the collective size of all vectors in a batch, we also had no convenient way to limit the size of an individual vector. (One can write elaborate code case-by-case, but this does not scale and is hard to maintain.)

## RowSet Abstraction Solution

Drill's RowSet abstraction solves these issues by providing an easy-to-use, memory aware way to write to and read from vectors. Drill already had a set of JSON-like vector readers and writers (often called the "complex" readers and writers.) These were redesigned to manage the complexity of structured types and to be memory aware.

The application sets a row batch size target and a maximum per-vector size. The application then writes data row-by-row, array-element by element and column-by-column. Once the current set of vectors would exceed the target size, we save the "overflow" row (including all its structs and arrays) and return the now-full vectors. The next batch automatically starts with the overflow row. The application simply writes each row, then asks, "can I write another". The details of vector overflow are handled entirely within the RowSet mechanism.

The result is that Drill now has much better control over its memory footprint than was previously possible. Vector internal fragmentation (wasted space) is minimized. Vector client code is much simpler.

The RowSet abstractions have also become our standard way to write unit tests since they provide a very simple way to declare a schema, populate vectors with expected values, and compare expected and actual results. There are actually two "layers" a base layer without size enforcement we use for testing, and a size-enforcing layer built on top of the base layer for use in Drill's "reader" operators.

The above is a brief overview of the mechanism. Additional documentation and examples are available in the [[Batch Handling Upgrades]] page. 

## RowSet Useful for Arrow?

As the primary developer of the work, I'd like to explore whether such a mechanism might also be useful to Arrow. Has the Arrow community created a solution to these problems? Do Arrow users run into the same kind of memory and accounting issues that Drill encountered? Is there a need for a simple way to write to, or read from, collections of (possibly-structured) vectors as a set of rows and columns?

Arrow improved and simplified Drill's original vector and metadata abstractions. As a result, some amount of work would be required to port the RowSet code from Drill's version of these classes to the Arrow versions. The question becomes: is there sufficient value to Arrow to justify that investment?