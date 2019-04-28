The Enhanced Vector Framework (EVF) provides a number of services to write to, and read from vectors. These services include:

* [**Column Accessors**](https://github.com/apache/drill/blob/master/master/exec/vector/src/main/java/org/apache/drill/exec/vector/accessor): a set of JSON-like readers and writers for each kind of Drill vector.
* [**Metadata Framework**](https://github.com/apache/drill/tree/master/exec/vector/src/main/java/org/apache/drill/exec/record/metadata): An enhanced set of classes to describe a Drill schema.
* [**Row Set Framework**](https://github.com/apache/drill/blob/master/exec/java-exec/src/test/java/org/apache/drill/test/rowSet/RowSet.java): a simple mechanism to create and read individual record batches, typically used for unit testing.
* [**Result Set Loader**](https://github.com/apache/drill/tree/master/exec/java-exec/src/main/java/org/apache/drill/exec/physical/rowSet): An extended version of the row set writer that manages memory usage, performs projection and more. Used thus far to build scan operators and record readers.
* [**Projection Framework**](https://github.com/apache/drill/tree/master/exec/java-exec/src/main/java/org/apache/drill/exec/physical/rowSet/project): Handles the complete set of tasks typical of scan operators.
* [**Operator Framework**](https://github.com/apache/drill/tree/master/exec/java-exec/src/main/java/org/apache/drill/exec/physical/impl/protocol) A refactored, simplified version of the Record Batch structure (which, despite its name, is actually an operator.)
* [**Scan Framework**](https://github.com/apache/drill/tree/master/exec/java-exec/src/main/java/org/apache/drill/exec/physical/impl/scan) Combines all of the above into a single mechanism to build a scan operator. You just add configuration and the format-specific code to load data into vectors.

This may seem like quite a bit to learn. Fortunately, for the most part, you set a few options and let the framework handle the rest. Where you must provide code (to create an operator, or write a batch reader), the framework makes that code as simple as possible by factoring out common tasks.

This guide is a high-level introduction to get you started. Much detailed information is available:

* [Row Set Framework](https://github.com/apache/drill/blob/master/docs/dev/RowSetFramework.md): An earlier, simpler version of this material.
* [[Batch Handling Upgrades]]: The design documents for this mechanism that explains how they work internally.
* [Extensive Java Package Javadoc](https://github.com/apache/drill/blob/master/exec/java-exec/src/main/java/org/apache/drill/exec/physical/rowSet/README.md) (also [here](https://github.com/apache/drill/blob/master/exec/java-exec/src/test/java/org/apache/drill/test/rowSet/package-info.java) and [here](https://github.com/apache/drill/blob/master/exec/vector/src/main/java/org/apache/drill/exec/vector/accessor/package-info.java)): Explains the usage and design of key EVF components.

Examples are often very useful to learn a new mechanism. Here are a few:

* [Example Unit Test](): Shows how to use the Row Set framework for tests. See also the many unit tests that now use the framework.
* [Text Reader v.3](https://github.com/apache/drill/blob/master/exec/java-exec/src/main/java/org/apache/drill/exec/store/easy/text/compliant/v3): Shows a conversion of the "compliant" (CSV) text reader to EVF.

The EVF is "enhanced" because it builds on quite a few mechanisms already in Drill including:

* The "complex" [readers](https://github.com/apache/drill/blob/master/exec/vector/src/main/codegen/templates/ComplexReaders.java) and [writers](https://github.com/apache/drill/blob/master/exec/vector/src/main/codegen/templates/ComplexWriters.java) used, among other places, by UDFs. (The complex writers use similar JSON-like API, but are a bit less flexible, and do not enforce vector memory limits.)
* The [column explorer](https://github.com/apache/drill/blob/master/exec/java-exec/src/main/java/org/apache/drill/exec/store/ColumnExplorer.java) which handles implicit file metadata columns and partition directory columns.
* The "first generation" [Scan operator](https://github.co/mapache/drill/blob/master/exec/java-exec/src/main/java/org/apache/drill/exec/physical/impl/ScanBatch.java) which demonstrated the many tasks required for scanners and readers to correctly manage value vectors.
