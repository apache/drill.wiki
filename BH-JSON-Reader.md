As previously mentioned, this project upgraded two readers to test out the various frameworks: the CSV reader and the JSON reader. The JSON reader has special challenges because of a set of semi-supported features. As we will see, upgrading JSON to handle supported features was simple. Problems arose, however, in the semi- and un-supported features of JSON. Additional issues arose when realizing that Drill's design for handling JSON has gaping design issues that we've tended to ignore, perhaps because JSON is not used as frequently as we'd expect.

## Requirements

Let's start with requirements.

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
| Semantic Parser | `JSONReader` | `JSONLoader` |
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

## Semantic Parser

The bulk of the actual JSON parsing work resides in the new [`parser`](https://github.com/paul-rogers/drill/tree/RowSetRev3/exec/java-exec/src/main/java/org/apache/drill/exec/store/easy/json/parser) package.

Briefly, the semantic parser creates a parse tree to parse each JSON element. Thus, there is a parser for the root object, another for each field, and more for nested maps. The idea is to use a separate class for each JSON element, then combine them into an overall parse tree for the file. This approach contrasts with the flags-and-states approach of the prior version: it kept track of differences by setting a large variety of flags. That approach, however, is very difficult to maintain, enhance and unit tests, hence the revised approach.

### Design Approach

The prior JSON reader has two notable characteristics:

* Much of the JSON structure is represented in the "complex writers".
* The JSON parser uses a large collection of flags to handle the various parse states.

Unlike the older complex writers, the result set loader makes no assumptions about how a reader wishes to structure its data. As indicated by recent JIRA tickets, we want slightly different rules for Parquet (declare types as required) than we want for JSON (all types must be optional.) With the old approach, we must add flags and modes to get the complex writes to behave differently for different readers.

The revised approach separates concerns. The result set loader simply loads columns, and has no opinion about the structure of the data (other than it be valid for Drill.) Semantic rule about data models are pushed into each reader where they belong.

Thus, for the JSON loader, it is the reader that decides data types, handles complex structures and so on. In particular, the "parse nodes" in the new design do a bit more work than in the old JSON reader, but the result set loader does less work than the old complex writers.

### JSON Loader Implementation

The [`JsonLoaderImpl`](https://github.com/paul-rogers/drill/blob/RowSetRev3/exec/java-exec/src/main/java/org/apache/drill/exec/store/easy/json/parser/JsonLoaderImpl.java) class is the core of the semantic processor. It:

* Holds onto the JSON parse options provided by the caller (by the `JSONBatchReader`).
* Reads and returns rows.
* Maintains the root of the parse tree for the document.
* Resolves ambiguous types (discussed below).
* Handles errors.
* Provides the input error recovery created by a community member.

### Jackson Parser

The Jackson JSON parser does the low-level parsing, providing a series of JSON tokens.

It is worth noting some details of the Jackson parser. First, it maintains its own internal state machine about the syntax of the JSON document. In this way, it is not a simple "tokenizer", it is a full parser in its own right. This behavior means that it is very, very difficult to get the parser to recover from errors. Once the parser gets into an error state, it does not want to come back out.

Second, it means that the semantic layer parser does not have to worry about syntax errors or details. The Jackson parser handles, say, the colons that separate key/value pairs, handles the difference between quoted and unquoted identifiers, and will catch invalid token sequences. The semantic parser just worries about a stream of valid tokens.

Third, the parser cannot handle look-ahead. Look-ahead, however, is often needed, so we must provide our own implementation in the form of the [`TokenIterator`](https://github.com/paul-rogers/drill/blob/RowSetRev3/exec/java-exec/src/main/java/org/apache/drill/exec/store/easy/json/parser/TokenIterator.java) class.

In general, look-ahead is difficult because we have to buffer the value of prior tokens. Fortunately, when parsing JSON, the only tokens that are subject to look-ahead are simple tokens such as `{`, `[`, and so on. So, the token iterator caches only simple tokens, but not token values.

## Parse Nodes

The semantic parser is based on the idea of a parse tree. Each node in the tree parses one JSON element, then passes control to child nodes to parse any contained elements. The idea is classic parser theory, but the implementation requires a bit of explanation. As we noted, the Jackson parser does syntax validation. All the semantic parser has to do is handle the meaning of the tokens (hence the name.)

Each parse node handles one JSON element: a map, a scalar, an array, etc. It understands the tokens expected in that specific point in the parse. Often this means dealing with a scalar or null, or dealing with a nested structure.

Since each node handles just one task, it is easy to reason about the nodes. Also, it is quite easy to assemble them to handle JSON structures of any depth.

Each parse node implements `JsonElementParser `:

```
  interface JsonElementParser {
    String key();
    JsonLoader loader();
    JsonElementParser parent();
    boolean isAnonymous();
    boolean parse();
    ColumnMetadata schema();
  }
```

Note: many parse node classes appear as classes nested inside other top-level classes. This was simply for convenience when developing as the classes were subject to rapid change. If desired, the classes can be pulled out to be top-level classes now that the structure has settled down.

### Root Parser

The top-level of a JSON document can be of two forms. First is the familiar sequence of objects:

```
{ a: ..., b: ... }
{ a: ..., b: ... }
```

The class `RootTupleState` parses this form. This class builds on the convention in the result set loader that rows and maps are both just tuples, and can be handled by the same `TupleReader` mechanism. Thus, the `RootTupleState` derives from `ObjectParser` which also parses JSON objects that represent Drill maps.

The other form of JSON is as an array of objects:

```
[
  { a: ..., b: ... },
  { a: ..., b: ... }
]
```

The `RootArrayParser` class parses this form. The array form has the slight advantage that it is valid JSON (which the first is not.) But, for all practical purposes, the sequence-of-objects form is easier to write and much more common.

Both parsers must detect EOF. The sequence-of-objects detects actual EOF, the top-level-array form just looks for the closing `]` token.

### Object Parser

The [`ObjectParser`](https://github.com/paul-rogers/drill/blob/RowSetRev3/exec/java-exec/src/main/java/org/apache/drill/exec/store/easy/json/parser/ObjectParser.java) class is the most complex part of the parser as it must handle a number of tasks:

* Recognize the list of name/value pairs that define the columns in a row or members of a map.
* If the key has not yet been seen before, use the type of the value to create a value vector to hold that value and a parser to parse the value.
* If the key has been seen before, retrieve the existing parser to parse the value.

The devil, as they say, is in the details. Suppose we see a new key. We must:

* Check if the key is projected. If not, create a `DummyValueParser` that will "free-wheel" over the (possibly complex) tree for the value.
* Determine the type of the value by looking ahead one (for scalars and objects) or several (arrays) tokens. For example, if the next token is an integer, we define the field to be of type `nullable BIGINT`.
* If the value is `null` or an empty array (`[ ]`), then create a special "deferred decision" parser as described later.

Most of the complexity in the object parser class deals with the ambiguities that arise from leading nulls or empty arrays. (More below.)

### Scalar Parser

[`ScalarParser`](https://github.com/paul-rogers/drill/blob/RowSetRev3/exec/java-exec/src/main/java/org/apache/drill/exec/store/easy/json/parser/ScalarParser.java) is the base class for the four JSON scalar types:

| JSON Type | Scalar Parser | Drill Type |
| --------- | ------------- | ---------- |
| TRUE, FALSE | BooleanParser | TINYINT |
| NUMBER_INT | IntParser | BIGINT |
| NUMBER_FLOAT | FloatParser | FLOAT8 |
| STRING | StringParser | VARCHAR |
| Any (text mode) | TextParser | VARCHAR |

Drill provides an "all-text" mode for JSON in which all scalar types are parsed as text. This mode can handle some type variation (10 and 10.1, say), but cannot handle variation from, say a scalar to an object. The `TextParser` class handles this case.

### Array Parser

JSON allows arrays of any of the JSON types. All array parsers derive from the [`ArrayParser`](https://github.com/paul-rogers/drill/blob/RowSetRev3/exec/java-exec/src/main/java/org/apache/drill/exec/store/easy/json/parser/ArrayParser.java). Array parsing is built up via composition of a parser for the array as a whole, plus a parser for the specific element type.

| JSON Element Type | Array Parser Class | Drill Type |
| ----------------- | ------------------ | ---------- |
| TRUE, FALSE | ScalarArrayParser + BooleanParser | TINYINT |
| NUMBER_INT | ScalarArrayParser + IntParser | BIGINT |
| NUMBER_FLOAT | ScalarArrayParser + FloatParser | FLOAT8 |
| STRING | ScalarArrayParser + StringParser | VARCHAR |
| Any (text mode) | ScalarArrayParser + TextParser | VARCHAR |
| OBJECT | ObjectArrayParser + ObjectParser | MAP |
| ARRAY | RepeatedListParser + element parser | (repeated) LIST |

JSON also allows hetrogeneous arrays as described in the List Vector section below.

In general, the array parser handles the array as a whole while the element parser parses each value. The array parser can handle `null` in place of the array; this simply translates to an empty array.

### Multi-Dimensional Arrays

JSON supports arrays to any depth. Drill has the special (and oddly named) `RepeatedListVector` for this case. (The name `Repeated` is, I suppose, in contrast to the "non-repeated" (but still repeated) `List` vector. You'll get used to it...) The repeated list vector is really a "repeated repeated something vector": it provides another layer of offset vector on top of a repeated type that carries its own offset vector. (By the way, Arrow has done a fine job of cleaning up this mess: arrow has just one `LIST` type that can be a list of anything, even other lists.)

So, to handle a multi-dimensional list, we have a `RepeatedListParser` for the outer dimensions, then we have an `ArrayParser` to parse the innermost dimension. This division of labor, while clunky to describe, turned out to be the cleanest implementation.

## Ambiguous Elements

All of the above would be really quite simple if JSON were well-behaved. But, JSON in the wild is complex (as we'll discuss below.) A whole set of parsers handles the ambiguities inherent in the JSON model:

* Runs of nulls before seeing a type
* Runs of empty arrays before seeing a type

## Design Flaws

## Experimental Workarounds

### Null Handling

### Empty List Handling

### Ambiguous Type Handling

* Type negotiator

## Union Support

## List Support

## Components

### Plugin

### Semantic Parser

### Element Parsers

## Future Work

* Move JSON options from session options to format plugin options to allow per-file (rather than per-session) values.