Drill uses *holders* to pass information to and from UDFs. This page provides reference material for the most commonly used data types and their holders.

## Holder Structure

Holders are simple structures. The following is a simplified form of the `Float8Holder` class:

```
public final class Float8Holder implements ValueHolder {

  public static final MajorType TYPE = Types.required(MinorType.FLOAT8);
  public static final int WIDTH = 8;

  public double value;
}
```

The class tells us Drill's internal notation for a required (that is, "non-nullable") `FLOAT8`. Tells us that the data values are 8-bytes wide. And, most importantly, it gives us the value as a Java double. (There are no getters or setters for the value; code generation does not use them.)

## Holder Source

As per Drill's hard-boiled habit in such matters, the holder classes are not documented in online documentation or the code. The source code (and now this page) is the only documentation. Holders are generated, so do a maven build of the Drill sources. Then, look for the holders in the `vector` project, in the `target/generated-sources` folder, in the `org.apache.drill.exec.expr.holders` package.

## Table of Holder Classes

The following is a table of the holder classes for each Drill type.

* In Drill terminology, "Required" means non-nullable, "Optional" means nullable. (Note that there are no holders for array types. UDFs cannot access array fields.)
* The type names are those used internally in the code in the `MinorType` enum which is accessible from the `TYPE` constant in each holder.
* Type names in bold are those most commonly used in UDFs.
* The Java type listed is that of the `value` member in the holder (where applicable.)

| Type | Required Holder | Optional Holder | Java Type | Notes |
| ---- | --------------- | --------------- | --------- | ----- |
| MAP | N/A | N/A | N/A | (1) |
| TINYINT | TinyIntHolder | NullableTinyIntHolder | byte | (2) |
| SMALLINT | SmallIntHolder | NullableSmallIntHolder | short | (2) |
| **INT** | IntHolder | NullableIntHolder | int | |
| **BIGINT** | BigIntHolder | NullableBigIntHolder | long | |
| **FLOAT4** | Float4Holder | NullableFloat4Holder | float | |
| **FLOAT8** | Float8Holder | NullableFloat8Holder | double | |
| DECIMAL9 | Decimal9Holder | NullableDecial9Holder | ?? | (3) |
| DECIMAL18 | Decimal18Holder | NullableDecial18Holder | ?? | (3) |
| DECIMAL28SPARSE | Decimal28SparseHolder | NullableDecial28SparseHolder | ?? | (3) |
| DECIMAL38SPARSE | Decimal38SparseHolder | NullableDecial38SparseHolder | ?? | (3) |
| DECIMAL28DENSE | Decimal28DenseHolder | NullableDecial28DenseHolder | ?? | (4) |
| DECIMAL38DENSE | Decimal38DenseHolder | NullableDecial38DenseHolder | ?? | (4) |
| MONEY | N/A | N/A | N/A | (4) |
| **DATE** | DateHolder | NullableDateHolder | ?? | (5) |
| **TIME** | TimeHolder | NullableTimeHolder | ?? | (5) |
| **INTERVAL** | IntervalHolder | NullableIntervalHolder | ?? | |
| **INTERVALDAY** | IntervalDayHolder | NullableIntervalDayHolder | ?? | |
| **INTERVALYEAR** | IntervalYearHolder | NullableIntervalYearHolder | ?? | |
| TIMETZ | N/A | N/A | N/A | (4) |
| TIMESTAMPTZ | N/A | N/A | N/A | (4) |
| TIMESTAMP | N/A | N/A | N/A | (4) |
| **VARCHAR** | VarCharHolder | NullableVarCharHolder | N/A | (6) |
| VAR16CHAR | Var16CharHolder | NullableVar16CharHolder | N/A | (6) |
| **VARBINARY** | VarBinaryHolder | NullableBinaryHolder | N/A | (6) |
| BIT | N/A | N/A | N/A | (4) |
| FIXEDCHAR | N/A | N/A | N/A | (4) |
| FIXED16CHAR | N/A | N/A | N/A | (4) |
| FIXEDBINARY | N/A | N/A | N/A | (4) |
| UINT1 | UInt1Holder | NullableUInt1Holder | ?? | (7) |
| UINT2 | UInt2Holder | NullableUInt2Holder | ?? | (7) |
| UINT4 | UInt4Holder | NullableUInt4Holder | ?? | (7) |
| UINT8 | UInt8Holder | NullableUInt8Holder | ?? | (4) |
| NULL | N/A | N/A | N/A | (4) |
| LATE | N/A | N/A | N/A | (4) |
| LIST | N/A | N/A | N/A | (4) |
| UNION | N/A | N/A | N/A | (4) |
| GENERIC_OBJECT | ?? | ?? | ?? | (8) |

Notes:

1. Maps are not accessible from UDFs. Instead, you can project map members to the top level and apply a UDF to that one member:
```
SELECT log2(`map`.`member`) FROM ...
```
2. These types are defined in Drill, but no reader currently produces columns of that type, so they are very seldom used.
3. Decimal support in Drill is considered experimental and is disabled by default.
4. These types are declared within Drill, but neither used nor tested. UDFs should not use them.
5. Dates and times are stored in "pseudo-UTC" as the seconds since the epoch, but in the server's own time zone.
6. Variable-width types require the use of Drill's direct memory buffer mechanism.
7. The unsigned integers are used for internal purposes. No readers create such types and so the types are not used in queries.
8. Generic objects are Java objects used only for system table queries.