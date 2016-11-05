# Code Generation

Drill relies heavily on code generation for the data-specific functionality in each operator. For example, the FilterBatch (implements the SQL WHERE clause) generates code for the actual filter condition. Code generation is necessary because Drill works with a large number of data types (over 120 different value vector implementations) and many kinds of expressions. The alternative, an interpreter, would be expensive to maintain (given the large number of value vector types) and slower to execute.

(Code generation seems to follow a pattern established by Hive? Need to research.)

## Code Generation Workflow

## Code Generation Components

* `CodeGenerator<T>`: generate the Java source code required to complete the implementation of an abstract template. `T` is the interface that results from compiling and merging the runtime code that is generated.
* `TemplateClassDefinition<T>`: Identifies the interface which the code will implement, along with the template code used to (what?). Also provides a serial number for classes generated from this template.
* `SignatureHolder`: (Seems to hold information about the class to be generated: methods and so on.)
* `CodeGeneratorMethod`: (Describes one method in the generated code: name, return value, arguments, etc.)
* `FunctionImplementationRegistry`:
* `OptionManager`: A Javascript-like, prototype-based "stack" of options set from various sources (system, query, etc.) (Used to customize code?)
* `MappingSet`: 
* `GeneratorMapping`: Maps the four standard "conceptual" methods (setup, eval, reset, cleanup) to the names of the actual method (if any) in the generated code.
* [`JCodeModel`](https://codemodel.java.net): "CodeModel is a Java library for code generators; it provides a way to generate Java programs." 