We are finally ready for the main event: the result set loader. This is the component that does the magic: assembles batches, handles projection, allocates batches, creates writers, handles overflow and more.

## Requirements

To understand the result set loader, it helps to start with requirements:

* Write to a set of batches (together, the "result set")
* Create and allocate the vectors and buffers needed for each batch
* Allow "early schema" (known up front) and "late schema" (discovered on the fly)
* Use the column writers to write data
* Orchestrate the vector overflow process
* Support projection push-down
* Implement the "vector persistence" required by Drill's iterator protocol

An informal requirement is to keep the application-facing API as simple as possible.

## Lifecycle

Another way to get a handle on the result set loader is to consider a typical lifecycle:

* Setup
  * Optionally specify a schema
  * Optionally specify a set of projected columns
* Per Batch
  * Start the batch
  * Write rows to the batch
  * Handle overflow, if required
  * Harvest the batch
* Wrap-up
  * Release resources

## Structure

The result set loader API is meant to be simple. See [`TestResultSetLoaderProtocol`](https://github.com/paul-rogers/drill/blob/RowSetRev3/exec/java-exec/src/test/java/org/apache/drill/exec/physical/rowSet/impl/TestResultSetLoaderProtocol.java)`.testInitialSchema()` for a simple example of the public API. (This test uses the test-only dynamic mechanism to write rows, but would work equally well using the form shown in the [[column writers|BH Column Writers]] section.)

The simple API masks a complex internal structure. The structure must handle a number of tasks:

* Hold onto the set of columns that make up a row (or map)
* For each column, hold onto the vector and its column writer
* Orchestrate activities that involve both the vectors and writers (such as allocation, overflow and so on.)

The classes that manage the write-time state are called "state" classes. It has been pointed out that this is confusing. These are not "state" in the sense of the name of a state. Rather, they are "state" in the sense of the opposite of "stateless." Writers and vectors are stateless, the column and other state add a stateful layer on top of them.

### Result Set Loader Implementation

The result set loader implementation class is [`ResultSetLoaderImpl`](https://github.com/paul-rogers/drill/blob/RowSetRev3/exec/java-exec/src/main/java/org/apache/drill/exec/physical/rowSet/impl/ResultSetLoaderImpl.java). Its primary task is to implement the lifecycle API, maintain a state machine that tracks the lifecycle, and hold onto the root row structure.

### Tuple State

Every batch is made of rows. A row is a collection of columns. The tuple state maintains the list of columns for the row. The same class also maintains the state for a map. (In Drill, rows and maps are both tuples.)

The tuple state accepts events from the result set loader and passes them down to each contained column. The tuple state is also the unit of schema evolution: it implements the callback from the tuple writer to add a column.

The tuple state is mostly a collection of very specific operations: the best way to understand it is simply to read the code and the ample comments within the code.

### Column State

A row is made up of columns (some of which are maps that contain another tuple.) A column is defined by three key attributes:

* Metadata
* Vector
* Writer

If the column is a map then it will also hold onto a tuple schema for the map, creating a recursive tree structure. (A similar structure exists for unions.)

The column state implements a state machine that tracks the column lifecycle:

* Normal: column is being written
* Overflow: the column has overflowed and has data "rolled over" to the "overflow" batch.
* LookAhead: the previous row has been harvested. The roll-over data is now in the main batch.
* NewLookAhead: the column was added in the overflow row. It did not exist in the harvest row, but exists internally and will exist in the next batch.

The job of the column state is to "do the right thing" in response to various events in the states defined above. Please see the code for a much more complete description as the set of operations best understood at the code level.

### Vector State

Most columns hold onto a vector. (The exception is a map as we'll discuss below.) If the column is unprojected (see below), then the vector might be null. Further, different vectors have different internal structure: nullable vectors, for example, have two "real" vectors: the bits and the data.

The vector state abstracts away this complexity by providing a defined API that is implemented as needed for the various cases described above. This allows the column state to be much simpler: the same "primitive" column state can handle required, optional and repeated vectors since the differences are handed within the vector state.

In addition, when overflow occurs, the column state will maintain two vectors: one for the full batch, another for the "look ahead" batch. By encapsulating the vector behavior in the vector state, the column state need not contain either redundant code, nor if-statements, to work with the two vectors.

### Column Builder

By now it should be clear that quite a bit of machinery is needed to maintain a column. For a primitive column we need the vector, the vector state, the writer, the column state. Arrays and maps add additional structure. Building this structure is a task in its own right.

The [`ColumnBuilder`](https://github.com/paul-rogers/drill/blob/RowSetRev3/exec/java-exec/src/test/java/org/apache/drill/test/rowSet/schema/ColumnBuilder.java) class tackles this work. It also handles the task of parsing metadata to determine which kind of column to create. While "mainstream" Drill has only a few types, the addition of unions, lists and repeated lists adds quite a bit of complexity.

## Vector Overflow

All of the above machinery is in support of one specific task: handling vector overflow. As noted in previous sections, overflow occurs when we decide that we have a value to write to a vector, do not have room in the vector, and decide that we don't want to increase the size of the vector. Instead, we create a new vector and place the data in that new vector.

### Overflow Use Cases

This turns out to be extremely finicky. We must handle many cases such as:

* For a simple fixed-width vector, simply create the new vector and write the value in the first position of that new vector.
* For an array of fixed-width values, we must also copy all previous values for the same row. (If the array is multi-dimensional (an array of maps containing an array of `INT`s, say), we must copy values for all arrays in the current row.)
* For a `VarChar` or array vector, we must consider the offset vector. We cannot simply copy the offsets, since the offsets are different in the new vector. Instead, we must use the "old" offset values to calculate new offset values for the new vector.

The tuple state, column state and vector state classes were created as a way to manage the complexity of this process: each handles one particular bit of the process, delegating work downward. For example, when working with arrays, the array column state will determine the extent of the array, then push that data downward. (In practice, this is maintained as row-start positions in the associated writer index.)

### Look-ahead Vectors

Overflow works by maintaining two vectors: the "main" vector that holds the data to be "harvested" for the current batch, and a "look-ahead" batch holding the first row of data for the next batch. Rather than move the data twice (from main batch to overflow and back), we "exchange" buffers between the two batches. (This is like a transfer pair, but bidirectional.)

One implication of this design is that, when doing memory planning for an operator that uses this mechanism, assign the operator *2* batch units: one for the main batch, another for the overflow.

### Schema Considerations

Consider how to requirements cited above interact. Suppose an application writes a row and encounters overflow. Suppose that, in the same row, the application decides to add column `x`. The only value for 'x' will be written into the look-ahead batch. What do we do?

We have two choices:

* Include column `x` in the full batch, even though all its values will be NULL.
* Omit `x` from the full batch, but add it to the next batch.

One could argue both cases. The current code choose the second. The reason is this. Suppose that overflow occurred on row 1000. The batch that results will contain rows 1-999.

Suppose that, rather than overflowing, the application had decided to stop reading just before the overflow row. The resulting batch would contain rows 1-999 and would not contain column `x`. (`x` will be in the next batch.)

The application receiving the batch should not know or care which case occurred: overflow or stopping at 999. To keep things simple, we make the overflow case look like the stop-at-999 case by omitting column `x`.

### Implementation Details

The best way to understand this process is to read the code, run the tests, and step through the process. Expect to be confused the first few times. (Heck, *I* wrote it and *I'm* still confused at times.) Focus on each part rather than trying to understand the entire process in on go.

## Projection

As explained earlier, the result set loader mechanism is designed to help with projection. Suppose that the query asks for columns ('b', 'a'). Suppose that that we are in a scan operator and that the reader works with a table that can provide rows ('a', 'c'). Several steps are needed to project the table schema to the query schema.

The result set loader takes the project list. Each time the application (record reader in this case) asks to add a column, the result set loader consults its project list. Suppose the record reader adds column `a`. The result set loader notices that `a` is projected and thus creates a vector, writer column state and so on as described above.

Then, the record reader asks to create column `c`. The result set loader finds that `c` is not projected. But, the record reader presumably wants to write the values anyway (such as for CSV.) So, the result set loader constructs a "dummy" column that has a dummy writer, but with no underlying vector.

The example above illustrates work that must be done elsewhere: how to fill in the missing column `b`, and how to reorder the table columns into the order desired by the query. That is the job of the projection mechanism in the scan operator. (This discussion again highlights a key design philosophy: break tasks into small pieces, then build up the complete functionality via composition.)

## Harvest Operation



## Schema Versioning

### Version Numbering

### Public Schema


## Vector Persistence

## Unit Tests
