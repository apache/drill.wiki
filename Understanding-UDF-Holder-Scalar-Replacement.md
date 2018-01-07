## Scalar Replacement

Drill uses holder objects to pass values around the generated code, and to pass data into our out of functions (both Drill built-in functions and UDFs.) The holders require that Java create a new instance for each holder for each data row. While Java is very efficient in this operation, the original Drill designers thought they could do even better by rewriting byte codes to replace the holders with simple Java variables (so-called "scalar replacement".)

Since Java 8, the Java JIT compiler performs scalar replacement quite effectively. However, Drill was designed for (and still requires) Java 7, and so Drill implements its own, ad-hoc version of scalar replacement. The mechanism takes the compiled generated code as input, then rewrites the Java byte codes to replace the holder objects with simple Java primitives. Here is a highly simplified example. Suppose we start with the example we used earlier:

```
public void eval(int rowIndex) {

  NullableBigIntHolder bHolder = new NullableBigIntHolder();
  NullableBigIntHolder cHolder = new NullableBigIntHolder();
  NullableBigIntHolder dHolder = new NullableBigIntHolder();

  bVector.getAccessor().get(rowIndex, bHolder);
  cVector.getAccessor().get(rowIndex, cHolder);

  if (bHolder.isSet == 0 || cHolder.isSet == 0) {
    dHolder.isSet = 0;
  else {
    BigIntHolder in1 = bHolder;
    BigIntHolder in2 = cHolder;
    BigIntHolder out = dHolder;
    { // Inlined BigIntBigIntAdd
      out.value = (long) (in1.value + in2.value);
    }
    dHolder.isSet = 1;
    dHolder.value = out.value;
  }
  dVector.getMutator().set(rowIndex, dHolder);
}
```

Drill will rewrite the byte codes to be the equivalent of the following:

```
public void eval(int rowIndex) {

  long bHolder_value;
  int bHolder_isSet;
  long cHolder_value;
  int cHolder_isSet;
  long dHolder_value;
  int dHolder_isSet;

  bHolder_isSet = bVector.getAccessor().isSet(rowIndex);
  cHolder_isSet = cVector.getAccessor().isSet(rowIndex);
  if (bHolder_isSet == 0 || cHolder_isSet == 0) {
    dHolder_isSet = 0;
  else {
    int in1_value = bHolder_value;
    int in2_value = cHolder_value;
    int out_value;
    { // Inlined BigIntBigIntAdd
      out_value = (long) (in1_value + in2_value);
    }
    dHolder_value = out_value;
    dHolder_isSet = 1;
    dVector.getMutator().set(rowIndex, dHolder_value);
  }
}
```

Note that you can never see the above code: no source code exists; the work was done at the byte-code level. This also partly explains why you can't step through your UDF code in the debugger: the code that Drill executes is two steps removed from the code that you wrote.

The above example shows why we have the two rules for holders (don't call methods, don't pass them to other functions). Doing so will prevent Drill from performing scalar replacement. (The mechanism will detect these references and will skip the replacement if they are found.)

This raises an interesting question. In preparing the above example, we replaced holder-oriented calls to the vector accessor and mutator with scalar-oriented calls. Does Drill actually do this internally? Since the resulting code is not readily available, we cannot easily check.