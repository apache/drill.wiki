This is a practical guide, so let's immediately start using the EVF in its simplest form: the Row Set framework used to create, read and compare record batches in unit tests. The row set framework makes a number of simplifying assumptions to make tests as simple as possible:

* When creating a batch, we define the schema up front.
* No projection, null columns, or type conversion is needed.
* Batches are "small"; the framework does not enforce memory limits.

In this example, we refer to [this documentation](https://github.com/apache/drill/blob/master/docs/dev/RowSetFramework.md) and the [ExampleTest](https://github.com/apache/drill/blob/master/exec/java-exec/src/test/java/org/apache/drill/test/ExampleTest.java) class.

## Create a Test File

Since the row set framework is typically used in a test, our example will work in that context. Find a handy spot within Drill to define your temporary test file. (Unfortunately, Drill is not designed to allow you to create these files as a separate project outside of Drill.) You can create the file [in the test package](https://github.com/apache/drill/tree/master/exec/java-exec/src/test/java/org/apache/drill/test) if you like.

```
public class ExampleTest extends SubOperatorTest {

  @Test
  public void myTest() {
  }
}
```

The [`SubOperatorTest`](https://github.com/apache/drill/blob/master/exec/java-exec/src/test/java/org/apache/drill/test/SubOperatorTest.java) base class takes care of configuring and launching an in-memory version of Drill so that you can focus on the specific test case at hand.

## Define Your Schema

Next define your schema using the [`SchemaBuilder`]() class. Careful, there are two such classes in Drill: you want the one in the 'metadata` package. Let's define a simple schema with two columns: a non-nullable `Int` and a nullable `Varchar`.

```
import org.apache.drill.exec.record.metadata.SchemaBuilder;
import ...MinorType;
...

  @Test
  public void myTest() {
    final TupleMetadata schema = new SchemaBuilder()
      .add("id", MinorType.INT)
      .addNullable("name", MinorType.VARCHAR)
      .buildSchema();
  }
```

Some things to note:

* The schema builder allows a fluent notation which is very handy in tests. Production code is never this easy since the schema is not known at compile time.
* The `add()` methods typically add a column with no options which is a non-nullable (AKA Required) column.
* The `addNullable()` methods add a nullable (Optional) column.
* Drill defines to `MinorType` classe the import shown above to get the correct one.
* The result is a [`TupleSchema`](). The schema builder an also build a [`BatchSchema`]() by calling `build()`. `BatchSchema` is used by the [`VectorContainer`]() class, but `TupleSchema` holds a more complete set of metadata, and can define extended types properly that `BatchSchema` cannot.



The