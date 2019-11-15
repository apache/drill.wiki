# Create the Storage Plugin Schema and Table

A storage plugin represents a storage engine: a collection of one or more tables, possibly organized into one or more schemas. This forms a three-part hierarchy:

* Storage engine (plugin)
* Schema (to any depth)
* Tables

We've defined the plugin. Now we need to define the schema and tables.

## Define a Schema

The storage plugin operates at both plan and run times. The first step is to define one or more schemas that define the tables available to users. The details of the schema are unique to your plugin; here we'll cover the generalities. (Note that the term "schema" here is in the sense of a collection of tables, not in the sense of the set of columns within a table.)

Drill uses [Apache Calcite](https://calcite.apache.org/) as its planner. Calcite is a bit of a black art, but here are some basics.

Calcite defines a "default" schema for each storage plugin which is the one used if you simply use the plugin name itself followed by a table name:

```
SELECT * FROM examplePlugin.aTable
```

In this case, Calcite will look up the table `aTable` in our default schema.

Calcite also allows you to define nested schemas. For example, if we are connecting to MySQL, we must first specify a database, then a table within the database: 

```
SELECT * FROM examplePlugin.aSchema.aTable
```

Here, Calcite will first resolve the schema name (`aSchema`) within the default schema, then will resolve the table name within the nested schema.

To keep this example simple, we assume our tables reside in the default schema.

### How Calcite Finds your Schema

At this point, it is worth knowing how all the pieces fit together.

* Drill Uses the plugin config name to find the storage plugin config
* Drill Uses the plugin config class to find your plugin.
* Calcite asks the plugin for a schema factory to provide the default schema for your plugin.
* Calcite asks the default schema to resolve the nested schema name (if any).
* Calcite asks the schema to resolve the table name.

### Schema Factory

Calcite uses a schema factory class to create your schemas as needed. For our example, we'll create a default schema that contains a single table, "myTable". We pass along the plugin because a real implementation will likely obtain the list of schemas or tables from an external system.

One note of caution: Calcite recreates your schema classes over and over when planning each query. If schema and/or table creation is costly, consider implementing a cache.

Create the Schema Factory class:

```
public class ExampleSchemaFactory extends AbstractSchemaFactory {

  public static final String MY_TABLE = "myTable";

  private final ExampleStoragePlugin plugin;

  public ExampleSchemaFactory(ExampleStoragePlugin plugin) {
    super(plugin.getName());
    this.plugin = plugin;
  }

  @Override
  public void registerSchemas(SchemaConfig schemaConfig, SchemaPlus parent)
      throws IOException {
    parent.add(getName(), new DefaultSchema(getName()));
  }

  class DefaultSchema extends AbstractSchema {

    DefaultSchema(String name) {
      super(Collections.emptyList(), name);
    }

    @Override
    public Table getTable(String name) {
      if (MY_TABLE.contentEquals(name)) {
        return null; // TODO
      }
      return null; // Unknown table
    }

    @Override
    public Set<String> getTableNames() {
      return Sets.newHashSet(MY_TABLE);
    }

    @Override
    public String getTypeName() {
      return ExampleStoragePluginConfig.NAME;
    }
  }
}
```

## Create the Schema Factory Instance

Create the schema factory in the storage plugin:

```
  private final ExampleSchemaFactory schemaFactory;

  public ExampleStoragePlugin(ExampleStoragePluginConfig config,
      DrillbitContext context, String name) throws IOException {
    super(context, name);
    this.config = config;
    schemaFactory = new ExampleSchemaFactory(this);
  }

  @Override
  public void registerSchemas(SchemaConfig schemaConfig, SchemaPlus parent) throws IOException {
    schemaFactory.registerSchemas(schemaConfig, parent);
  }
```

### Test Schema Resolution

We can now test that the schema resolution works. Add the following test:

```
  @Test
  public void test() throws Exception {
    String sql = "SELECT * FROM sumo.logs.all";
    queryBuilder().sql(sql).run();
  }
```

Set breakpoints in the following methods:

* `ExampleStoragePlugin.registerSchemas`
* `DefaultSchema.getTable`

Run the test. You should see the debugger stop in each method (multiple times.) If so, then the name resolution works and we are ready to move on to creating tables.

If not, then double-check that the naming works correctly:

* Register schemas in the storage plugin.
* Give the default schema the same name as given to your plugin in its constructor (not necessarily the name defined in your config class.)
* Give the default schema no parent path.
* If you include a nested schema, in the default schema `getSubSchema` method, be sure to give it the sub-schema name and the path of its parent (the default schema.)
* Provide the `getTable` method (which does nothing yet.)

Debugging though Calcite is a bit tricky; best to sort out any issues using the hints above.

## Table Definition

The next step in the name resolution process is to provide the class that represents the resolved table name in a query:

```
SELECT * example.myTable;
```

Drill gives you complete flexibility: you can match existing tables, you can have a fixed set of tables, or you can even create tables on the fly (as the "mock" storage plugin does.) You can also store as little or as much information as you want in your table definition.

For our example, we will support a single table name, and the only information we need is the table names. As a result, we can use Drill's table class directly. However, if we needed more table information or logic, we could create our own table class.

In our nested schema we will resolve our one and only table name:

```
  class LogSchema extends AbstractSchema {
    @Override
    public Table getTable(String tableName) {
      if (MY_TABLE.contentEquals(tableName)) {
        return new DynamicDrillTable(plugin, plugin.getName(), new ExampleScanSpec(tableName));
      }
      return null;
    }
```
