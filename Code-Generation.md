# Code Generation

Drill relies heavily on code generation for the data-specific functionality in each operator. For example, the FilterBatch (implements the SQL WHERE clause) generates code for the actual filter condition. Code generation is necessary because Drill works with a large number of data types (over 120 different value vector implementations) and many kinds of expressions. The alternative, an interpreter, would be expensive to maintain (given the large number of value vector types) and slower to execute.

(Code generation seems to follow a pattern established by Hive? Need to research.)

## Code Generation Workflow

## Code Generation Components

* `CodeGenerator<T>`: generate the Java source code required to complete the implementation of an abstract template. `T` is the interface that results from compiling and merging the runtime code that is generated.
* `TemplateClassDefinition<T>`: 
* `FunctionImplementationRegistry`:
* `OptionManager`: 
* `MappingSet`: 
* `GeneratorMapping`: Maps the four standard "conceptual" methods (setup, eval, reset, cleanup) to the names of the actual method (if any) in the generated code.
* [`JCodeModel`](https://codemodel.java.net): "CodeModel is a Java library for code generators; it provides a way to generate Java programs." 