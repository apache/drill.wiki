# Drill Runtime Model

The runtime model describes the portion of Drill that executes a query. As described in the [Drill documentation](http://drill.apache.org/docs/query-stages/), each query is submitted by the user, is parsed, is planned, then is executed. During the planning phase, Drill works with _definitions_ or _descriptions_ of how the query is to be run. At run time, those definitions turn into actual running code distributed across Drillbits. What we call the Runtime Model here is the same the "Execution Operation" query state in the Drill docs.

Drill is one of a large family of big-data tools that use the DAG (directed acyclic graph) execution model. Here we describe the model in very high-level terms. The story here is a gross over-simplification of Drill internals. However, it gives us a framework to build upon as we work through actual Drill implementations.

# Execution Graph

The runtime model is based on an execution graph composed of three kinds of _nodes_:

* **Sources** which read data from outside of Drill,
* **Transforms** which modify the data in some manner specified by the query, and
* **Sinks** which write data to a destination outside of Drill.

Drill execution graph nodes are joined by _edges_ realized as _tuple sets_. (In data base terms, a _tuple_ is a row or record. A tuple set is a collection or rows or records.) Sources produce (but do not consume) tuple sets, sinks consume (but do not produce) tuple sets, and transforms both produce and consume tuple sets. Note that edges are sets of tuples, not a single tuple. Tuple sets themselves are implemented as columnar _value vectors_, as described [here](http://drill.apache.org/docs/value-vectors/).

The terms used here are generic; Drill itself uses other terms which we'll come to later.

### Sources

Drill defines two types of sources:

* **[[Record Readers]]** (also called _scanners_) which read data from files, databases and the like, and
* **Receivers** which read data over the network from other Drillbits.

### Sinks

Drill defines three types of sinks:

* **Writers** which write query results to a file (as part of a CREATE TABLE AS, or CTAS, query),
* **Senders** which transmit data to another Drillbit over the network, and
* **Clients** which convert results into a form required by a client application.

### Transforms

Drill includes a large set of transforms, many more than can be listed here. Transforms can be characterized by a triple of `(input, operation, output):

* **Input**: A set of one or more tuple sets. Transforms are characterized as having an input cardinality of 1 (such as a filter), or many.
* **Operation**: What the transform does.
* **Output**: A set of one or more tuple sets. Again, Transforms are characterized as having a single output or possibly multiple outputs.

### Tuple Sets

Queries conceptually work with one tuple at a time. In practice, however, considerable efficiencies result from working with _batches_ of tuples in a single operation. Further efficiencies are gained from columnar representation of the data. In theory, a transform can use very efficient code to spin through a single column of data to, say, select rows that meet a filter condition, or to produce a sum.

Drill tuple are best thought of as a set of tuples, represented as column vectors. Conceptually, tuples form a grid: rows horizontally, columns vertically. Every column represents the same number of rows (though the details get quite complex.) Readers often _rotate_ a row-based format to columnar, and clients often rotate the data back to row-based.

((Insert example.)) 

### Execution Graph

The result is the classic DAG data flow model:

((Insert picture))

## Fragments

Drill is distributed. This means that the execution graph does not run on a single machine, instead it is split into a series of _fragments_ (sub graphs). Data is sent over the network from one subgraph to another: from a _sender_ in one fragment to a _receiver_ in another.

Because of the way fragments are implemented, you will often see the term "operator tree" used for the sub-graph of nodes that appear within a single fragment. The root of the tree is a sender, the leaves are sources: either readers or receivers. Data flows from the leaves to the root. The term _downstream_ refers to data flow direction (toward the root), while the term _upstream_ refers to the source of data: toward the leaves.

# Implementation

The above is a greatly simplified overview. Let's see how Drill implements the execution graph in practice.

* [[Tuple Sets]]
* [[Operator Creation]]
* [[Transforms (Record Batches)|Record Batches]]
* [[Operator Code Generation]]
* [[Filter Operator Case Study]]
* [[Drill Executor Memory Management]]

# References

* [Runtime Overview](https://drive.google.com/open?id=0B5e9u-wpVL1wflBPbEloVGdkb096UW5DNnNoWEVQcXdpQk81STNpMzAwU2pkR0hhdThleWM) (MapR Internal)