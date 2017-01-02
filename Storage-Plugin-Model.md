# Overview

# Storage Plugin API

A storage plugin provides access to a set of tables. In Hadoop-based systems, tables are implemented as files in the HDFS file system, so Drill's primary storage plugin is the `FileSystemPlugin`. Since a file system stores many kinds of files, the file system plugin is associated with a collection of format plugins (see below). Drill supports any arbitrary storage plugin, including for systems other than file systems.

The storage plugin is a plan-time concept and is not directly available at run time (while fragments execute.) The storage plugin itself is meant to be a light-weight description of the external system and, as such, can be created and discarded frequently, even within the scope of a single query plan session.

A storage plugin itself is a "type": it provides system-specific behavior but typically provides the ability to define multiple storage system *instances* for a given storage plugin *type*. It is these instances that we see in the storage plugin section of the Drill UI: we often call these storage plugins, but they are really storage plugin *configurations*: the information needed to define a specific instance.

Every storage plugin must implement the `StoragePlugin` interface, often by subclassing the `AbstractStoragePlugin` class. Each storage plugin also defines a Jackson-serialized configuration object which extends `StoragePluginConfig`: it is the JSON-serialized version of this object which we see in Drill's storage plugin web UI.

Drill provides a top-level namespace of storage plugins. The names here are not the storage plugin names (types) themselves, but rather the names associated with storage plugin configurations. (The schema name space also holds the names of *schemas*, which will be discussed later.) Then each storage plugin defines a name space for tables:

```
SELECT * FROM `myPlugin`.`myTable`
```

Here, `myPlugin` is the name of a storage plugin *configuration* (that maps to a storage plugin via the `type` field in the configuration), and `myTable` is a table defined by that plugin instance.

## Storage Plugin Lifecycle

The best way to understand a storage plugin is to sketch out the storage plugin lifecycle as seen from a single query.

The following setup steps make the plugin available to use:

* The developer defines a storage plugin class that implements the `StoragePlugin` interface.
* The developer also provides a `drill-module.conf` file that adds the developer's package to the Drill scan path.
* The developer may also provide a `bootstrap-storage-plugins.json` file that is used to create the initial set of plugin configurations when Drill first starts.
* At startup, Drill scans the class path looking for `drill-module.conf` files, and loads each, which adds the custom plugin package to the scan path.
* Drill then scans the scan path looking for classes that extend `StoragePlugin`. Each is registered as a storage plugin (type), keyed by the type of the first argument to its (required) three-argument constructor. The first argument is the plugin configuration, so this provides a link from the plugin configuration class to the plugin itself.
* Drill checks if the storage plugin configuration registry has any entries. If so, Drill loads them. If not, Drill loads `bootstrap-storage-plugins.json` instead.
* The user defines a storage plugin configuration that creates a entry in Drill's global schema name space.

Now the plugin is available to users. Each query does the following to find the storage plugin:

* Drill looks for the schema name space portion of the table name: the `myPlugin` in the earlier example.
* Drill uses that name to look up the storage plugin configuration in the schema name space.
* Drill looks at the `type` field to identify the type of the schema. The type for storage plugins is `file` (sic).
* Drill uses the class of the storage plugin configuration as a key to locate the constructor for the storage plugin itself.
* Drill creates an instance of the storage plugin to use for the query. Actually, Drill will create multiple instances as planning proceeds.

Next the planner must resolve the table name:

## Storage Plugin Configuration

## Plan-time Operations

# Format Plugin API

## Format Plugin Lifecycle

# Scan Operators

# Comments on Current Design

A number of improvements are possible to the current design.

* Each plugin should have a registration file that identifies the class name of the plugin. It is far cheaper to search for such files than to scan every class looking for those that extends some particular interface.
* Each plugin should use annotations to provide static properties such as the plugin tag name (`file`, `mock` or whatever) instead of looking for the type of the first constructor argument as is done now.
* Rather than searching for a known constructor, require that plugins have no constructor or a zero-argument constructor. In the plugin interface define a `register` method that does what the three-argument constructor currently does. This moves registration into the API rather than as a special non-obvious form of the constructor.
* 