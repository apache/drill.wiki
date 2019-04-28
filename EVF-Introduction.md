The Enhanced Vector Framework (EVF) provides a number of services to write to, and read from vectors. These services include:

*

This guide is a high-level introduction to get you started. Much detailed information is available:

Examples are often very useful to learn a new mechanism. Here are a few:

The EVF is "enhanced" because it builds on quite a few mechanisms already in Drill including:

* The "complex" [readers](https://github.com/paul-rogers/drill/blob/master/exec/vector/src/main/codegen/templates/ComplexReaders.java) and [writers](https://github.com/paul-rogers/drill/blob/master/exec/vector/src/main/codegen/templates/ComplexWriters.java) used, among other places, by UDFs. (The complex writers use similar JSON-like API, but are a bit less flexible, and do not enforce vector memory limits.)
* The [column explorer](https://github.com/paul-rogers/drill/blob/master/exec/java-exec/src/main/java/org/apache/drill/exec/store/ColumnExplorer.java) which handles implicit file metadata columns and partition directory columns.
* The "first generation" [Scan operator](https://github.com/paul-rogers/drill/blob/master/exec/java-exec/src/main/java/org/apache/drill/exec/physical/impl/ScanBatch.java) which demonstrated the many tasks required for scanners and readers to correctly manage value vectors.