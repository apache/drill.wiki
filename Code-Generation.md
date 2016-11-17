# Code Generation

Drill relies heavily on code generation for the data-specific functionality in each operator. For example, the FilterBatch (implements the SQL WHERE clause) generates code for the actual filter condition. Code generation is necessary because Drill works with a large number of data types (over 120 different value vector implementations) and many kinds of expressions. The alternative, an interpreter, would be expensive to maintain (given the large number of value vector types) and slower to execute.

Drill has two major forms of code generation:

1. The FreeMarker-based code generation done during the build process, and
2. The `JCode`-based code generation done at execution time.

This writeup focuses on the second form.

(Code generation seems to follow a pattern established by Hive? Need to research.)

## Topics

Code generation is a complex topic covered over multiple pages:

* [[Code Generation Workflow|CG Workflow]]
* [[Components|CG Components]]
* [[Code Cache|CG Code Cache]]
* [[Code Transformations|CG Code Transformations]]
* [[Scalar Replacement|CG Scalar Replacement]]
* [[Compilation Framework|CG Compilation Framework]]

## References

Compilers:

* [`JavaCompiler`](http://docs.oracle.com/javase/6/docs/api/javax/tools/JavaCompiler.html) in the JDK.
* [`javax.tools`](http://www.ibm.com/developerworks/java/library/j-jcomp/) explanation.
* [Janino Compiler](http://janino-compiler.github.io/janino/)

Byte code manipulation:

* [ASM Package](http://asm.ow2.org/)
* [ASM Tutorial](http://download.forge.objectweb.org/asm/asm4-guide.pdf)
* [Merging Class Methods with ASM](http://www.jroller.com/eu/entry/merging_class_methods_with_asm)
* [Scalar replacement research paper](http://ssw.jku.at/Research/Papers/Stadler14PhD/)
