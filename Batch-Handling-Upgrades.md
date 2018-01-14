The batch handling framework consists of a number of layers that combine to enable Drill to control the size of each record batch, which in turn allows Drill to implement effective memory management and admission control.

The material here starts with concepts, then provides a tour of the various components. Each component is heavily commented, so after reading this material, you should be able to get the details from the code itself.

* [[Conceptual Overview|BH Conceptual Overview]]
* [[Components|BH Components]]
* [[Code|BH Code Intro]]
* [[Metadata|BH Metadata]]
* [[Row Set Mechanism|BH Row Set Mechanism]]
* [[Column Accessors|BH Column Accessors]]
* [[Column Readers|BH Column Readers]]
* [[Column Writers|BH Column Writers]]
* [[Result Set Loader|BH Result Set Loader]]
* [[Operator Framework|BH Operator Framework]]
* [[Projection Framework|BH Projection Framework]]
* [[Scan Framework|BH Scan Framework]]
* [[Mock Reader|BH Mock Reader]]
* [[Easy Format Plugin|BH Easy Format Plugin]]
* [[CSV (Compliant Text) Reader|BH Compliant Text Reader]]
* [[JSON Reader|BH JSON Reader]]
* [[Conclusion and Future Work|BH Future Work]]

7. Mock reader. CSV reader. Easy format plugin. Concept of Parquet support.

8. JSON concepts. JSON issues. Revised JSON parser. JSON semantics. Open issues. Possible opportunities.

9. Future opportunities. Code generation. Plugin APIs. Reader retrofits. Fixed-size buffers.
