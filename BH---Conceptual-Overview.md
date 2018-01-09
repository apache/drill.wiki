Memory management is a core service in a query engine. The Batch Handling project came about in support of enhancement memory management in Drill. This page discusses the motivation for the project. A more detailed version of this information can be found in [DRILL-5211](https://issues.apache.org/jira/browse/DRILL-5211).

## Original Drill Memory Management

The original Drill design appeared to be based on two complementary assumptions:

* The user will ensure that Drill is provided with sufficient memory for each query and,
* Memory management is best handled as a negotiation among operators within a minor fragment.

### User-Centric Memory Management

Drill is an in-memory, big-data query engine. Drill benefits from generous memory allocation. As originally designed, all operators work in memory. For example, to sort 1 TB of data, Drill would need 1 TB of memory (distributed across all nodes) to hold the data in memory during the sort. Since only the user knows the size of the queries to be run, and the user can make decisions about number of nodes, and memory per node, then the user is really the best one to ensure that Drill is provided with sufficient memory to run the desired queries.

While this is a very simple and clear design, it turned out to not be workable in a multi-user environment: there is simply no good way for multiple users to coordinate to decide on memory usage, or to ensure that a query from one user does not use memory that another users may be planning to use.

### Operator Negotiation

Drill uses direct (not heap) memory to hold query data. Drill provides a very sophisticated memory manager to allocate, track, share, and release direct memory buffers. One of the features of the memory manager is a per-operator allocator which enforces a memory limit. For example, operator X may be given 1 GB of memory. The allocator will raise an exception if operator X asks for even a single byte over the limit. Operator X can also receive an OOM if either 1) the entire global memory pool is exhausted, or 2) the memory allocated to the minor fragment is exhausted.

The original design appeared to be that each operator would catch the out-of-memory (OOM) exceptions, then negotiate with other operators for additional memory by sending a `OUT_OF_MEMORY` status to downstream operators. For example, a reader that runs out of memory can stop reading the current row, send the OOM status downstream, then resume reading the row once it is called again (presumably with more memory.)

In practice, the mechanism was never fully implemented, nor is it clear that it could actually work. If, for example, operator X exhausts its local memory limit, sending OOM downstream won't change that fact. Operator code is made vastly more complex if each memory allocation is required to stop processing if OOM is returned. Further, most operators don't have much flexibility in managing memory: most operators work with a single batch and can't do useful work without sufficient memory for that batch. Buffering operators (sort, joins, etc.) might be able to take action in response to memory pressure (such as spilling). Since operators share a global memory pool, there is no good way for a sort for query Q1 to respond to memory pressures created by another sort in query Q1.

In short, the idea of operators negotiating memory among themselves is elegant, it is not entirely clear how to write code to realize the idea.

## Netty Slab Size

Drill uses Netty as its memory allocator. Any memory management solution should also be aware of a feature of Netty: the Netty slab size. Netty contains a [jemalloc](http://jemalloc.net)-like memory allocator that works with fixed-size blocks (subdivided into power-of-two slices). The default size of a Netty block is 16 MB (though the size can be configured.) If an application asks for memory larger than the block size, Netty allocates the memory from the OS. This leads to a possible fragmentation scenario: all memory may be on a Netty free list where it is available for allocations of 16 MB or smaller, but none is available from the OS for allocations of 32 MB or larger. (All allocations must be in power-of-two sizes.)

One possible solution is to increase the Netty slab size: but what is the largest size Drill will need? The maximum Drill vector size is 2 GB, so should the block size be that large? Are there reasons, aside from Netty concerns, to limit allocations in Drill? We'll discuss that issue below.

Another possible solution is to find a way to force Netty to release unused blocks back to the OS. The [jemalloc paper](https://people.freebsd.org/~jasone/jemalloc/bsdcan2006/jemalloc.pdf) suggests that the Linux implementation does, in fact, release empty blocks. Perhaps Netty does also, with proper configuration. However, this still does not address the issue that, due to some use pattern, each Netty block is partially allocated. In that case, no free blocks can be released.

The alert reader may be wondering how Java avoids these issues with Java objects. The answer is that the Java heap-based memory allocator is able to reallocate objects to coalesce free regions to create a single, large free block. Netty does not (and, indeed, cannot) provide this feature for direct memory.

The key design constraint highlighted by this discussion is: Drill should avoid allocating buffers larger than 16 MB. This won't solve all fragmentation issues, but it will help reduce the problems related to OS/Netty free list competition.

## Classic Database Memory Management: Fixed Size Blocks

It is worth remembering that the [classic approach](http://users.informatik.uni-halle.de/~hinnebur/Lehre/2008_db_iib_web/uebung3_p560-effelsberg.pdf) to database memory management is to create a *buffer pool* of fixed-size blocks. In a classic DB, the blocks correspond to disk pages, allowing very elegant paging of database page into and out of memory. The same system works for temporary results (which can be materialized as temporary files as needed in response to memory pressures.)

Indeed, the paper points out the classic problem with Drill's approach to variable-size block allocation:

bq.  Since pages cannot be displaced deliberately, variable-size pages would cause heavy fragmentation problems.

Indeed, we cannot displace Drill's memory pages (blocks), Drill's blocks are variable-size, and we do see memory fragmentation problems under heavy load.

Because Drill's design is now quite mature, we are not in a position to move to fixed-size pages (at least not in a single move.) We will return to this topic, however, in the conclusion to see how the mechanism described here can eventually allow the use of fixed-size pages, if doing so is ever desired.

## Requirements

From the above discussion, we can extract two key requirements:

* Provide a mechanism to control memory use so that queries succeed (or at least don't fail due to unexpected memory consumption).
* Work around the memory fragmentation issues inherent in the variable-size-page, unlimited-page-size, two-level memory allocator which Drill currently employs.

## Budget-Based Memory Management

To address the first requirement, Drill has discussed the idea of moving to a budget-based memory management concept. In brief, the idea is that each query is given some memory budget (using a mechanism discussed below). Once the query is given a memory budget, two things must follow:

* The memory must actually be available (prevent the over-subscription of physical memory inherent in the original Drill memory allocation design).
* Queries must implement mechanisms (such as spilling, reduced parallelism, etc.) to stay within their budget.

### Admission Control

The above is not quite complete, however. We must consider another factor: how is the budget provided? Drill currently allows an unlimited number of queries to run. How does one set a budget if one does not know the number of queries that will arrive?

The solution is to move to a throttling model similar to that in most other query engines. The system *admits* queries until resources are consumed, then enqueues additional queries until resources free up. Since it is quite difficult to predict the actual resource consumption of a query, we might use a hybrid model:

* The planner produces an order-of-magnitude estimate of memory needs for each query.
* The scheduler (*admission control* mechanism) assigns an actual budget and admits the query only when that budget can be provided.
* The query operates with the budget, even if the budget is not ideal, by spilling to disk or other means.

### Divide and Conquer

In this way, we divide scheduling into bite-size chunks, each of which can be refined in parallel:

* How to more accurately estimate the memory needs of a query.
* If a system is overloaded (queries are queued), how does the system determine which query to admit next (that is, establish a priority for queries, perhaps based on user, size, application, etc.)
* If memory management works at the system level, then add resource pools so that each is given a slice of resources, and manages its own slice separately.
* How to improve spilling performance, how to avoid spilling, and so on.

The budget-based approach is used in many products and is very well understood. However, we should always keep an open mind: perhaps there is some way to make the original design work. Perhaps Drill will end up being used only in use cases in which memory management, to this degree, is not important. So, this is just one possible design; we should always consider alternatives.

