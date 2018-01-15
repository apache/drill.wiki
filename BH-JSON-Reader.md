As previously mentioned, this project upgraded two readers to test out the various frameworks: the CSV reader and the JSON reader. The JSON reader has special challenges because of a set of semi-supported features. As we will see, upgrading JSON to handle supported features was simple. Problems arose, however, in the semi- and un-supported features of JSON. Additional issues arose when realizing that Drill's design for handling JSON has gaping design issues that we've tended to ignore, perhaps because JSON is not used as frequently as we'd expect.

## Requirements

To understand the JSON work, it is best to start with requirements.

* Use the Jackson JSON parser to produce a stream of JSON tokens.
* Create a record batch schema based on the type of the first value.
* Support two forms of records: a sequence of top-level objects, or a single array of objects.
* Read JSON scalars as either typed values or text (the so-called "all-text" mode.)
* Support maps and arrays of maps to any depth.
* Support varying types (maybe.)
* Support varying lists (maybe.)
* Suport two-dimensional lists.
* Support null values in place of lists, maps or scalars.

The original code handles all of the above with some caveats:

* Nulls cannot appear before a non-null value. (If they do, Drill guesses some arbitrary type.)
* Varying types is supported with unsupported Union and List vectors.
* List vectors support is very vague. List vectors themselves have many bugs. Other operators seem to not support a List of Unions.

The revised code has a different set of caveats:

* Handles any number of leading nulls, as long as a non-null value appears in the first batch.
* Handles List vectors, but other operators still don't handle them.
* Does not handle varying types (unions).

The discussion that follows will explain this odd turn of events.

## Structure

Structurally, the revised JSON reader follows the overall structure of the existing reader.

| Layer | Existing | Revised |
| ----- | -------- | ------- |
| Format Plugin | Derived from Easy plugin | Same, using new framework |
| Reader | Derived from `RecordReader` | Derived from `Managed Reader |
| Semantic Parser | `JSONReader` | `JSONParser` |
| Vector writer | Complex writers | Result set loader |
| Token Parser | Jackson parser | Jackson parser |

The [`json`](https://github.com/paul-rogers/drill/tree/RowSetRev3/exec/java-exec/src/main/java/org/apache/drill/exec/store/easy/json) package contains both the old and new JSON implementations. The old implementation is still used by the Drill function to parse JSON, by the Kafka plugin, and by the MapR-DB JSON format plugin.

### Format Plugin

The [`JSONFormatPlugin`](https://github.com/paul-rogers/drill/blob/RowSetRev3/exec/java-exec/src/main/java/org/apache/drill/exec/store/easy/json/JSONFormatPlugin.java) is modified as described in the [[Easy Format Plugin|BH Easy Format Plugin]] section:

* Uses the new `EasyFormatConfig` to configure the plugin.
* Implements `scanBatchCreator()` to create the scan batch mechanism.
* Provides the `JsonScanBatchCreator` class which builds up the scan operator from the required components, including the file scan framework and so on. Sets the type of null columns to nullable `VarChar` (a better guess than nullable `Int`.)
* Implements the `JsonReaderCreator` class to create JSON batch readers as needed.

### Batch Reader

As in the original implementation, the [`JsonBatchReader`](https://github.com/paul-rogers/drill/blob/RowSetRev3/exec/java-exec/src/main/java/org/apache/drill/exec/store/easy/json/JsonBatchReader.java) acts as a bridge between the scan operator and the JSON semantic parser:

* Opens the file described by a `FileWork` object.
* Retrieves JSON session options and passes them to the JSON semantic parser.
* Sets up a "type negotiator" (see below).
* On each call to `next()`, reads records from the semantic parser until the batch is full.
* Releases resources on `close()`

### JSON Loader

Continuing to follow the previous design, the new code defines a [`JSONLoader`](https://github.com/paul-rogers/drill/blob/RowSetRev3/exec/java-exec/src/main/java/org/apache/drill/exec/store/easy/json/JsonLoader.java) interface, akin to the prior `JSONReader` that defines the services to read JSON records. In keeping with a theme for this project, th interface is dead simple:

```
public interface JsonLoader {
  boolean next();
  void endBatch();
  void close();
}
```

Here, `next()` reads one record.

### Semantic Parser

The bulk of the actual JSON parsing work resides in the new [`parser`](https://github.com/paul-rogers/drill/tree/RowSetRev3/exec/java-exec/src/main/java/org/apache/drill/exec/store/easy/json/parser) package. That is complex enough that we'll explain it in it's own section.

Briefly, the semantic parser creates a parse tree to parse each JSON element. Thus, there is a parser for the root object, another for each field, and more for nested maps. The idea is to use a separate class for each JSON element, then combine them into an overall parse tree for the file. This approach contrasts with the flags-and-states approach of the prior version: it kept track of differences by setting a large variety of flags. That approach, however, is very difficult to maintain, enhance and unit tests, hence the revised approach.

## Semantic Parse

## Design Flaws

## Experimental Workarounds

### Null Handling

### Empty List Handling

### Ambiguous Type Handling

* Type negotiator

## Components

### Plugin

### Semantic Parser

### Element Parsers

## Future Work

* Move JSON options from session options to format plugin options to allow per-file (rather than per-session) values.
