## Scalar Replacement

The alert reader who is experienced in Java will have wondered about the use of the holder objects. Isn't it inefficient to create a holder for each parameter and output value for each function for each row? Indeed it is. To address this issue, Drill implements a very sophisticated scalar replacement mechanism. This mechanism takes the compiled generated code as input, then rewrites the Java byte codes to replace the holder objects with simple Java primitives. Here is a highly simplified example. Suppose we start with the example we used above:

```
public void eval(int rowIndex) {

  NullableBigIntHolder bHolder = new NullableBigIntHolder();
  NullableBigIntHolder cHolder = new NullableBigIntHolder();
  NullableBigIntHolder dHolder = new NullableBigIntHolder();

  bVector.getAccessor().get(rowIndex, bHolder);
  cVector.getAccessor().get(rowIndex, cHolder);

  if (bHolder.isSet == 0 || cHolder.isSet == 0) {
    dHolder.isSet = 0;
    dVector.getMutator().setNull(rowIndex);
  else {
    dHolder.isSet = 1;
    int in1_value;
    int in2_value;
    int out_value;
    { // Inlined BigIntBigIntAdd
      in1_value = bHolder_value;
      in2_value = cHolder_value;
      out_value = (long) (in1_value + in2_value);
    }
    dHolder_value = out_value;
  }
  dVector.getMutator().set(rowIndex, dHolder_value);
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
    dHolder.isSet = 1;
    dHolder.value = bigIntBigIntAdd(bHolder.value, cHolder.value);
  }
  dVector.getMutator().set(rowIndex, dHolder);
}
```

Note that you can never see the above code: no source code exists; the work was done at the byte-code level. This also partly explains why you can't step through your UDF code in the debugger: the code that Drill executes is two steps removed from the code that you wrote.
