# Test Data

When developing Drill it is handy to have a variety of test data available. Below is a partial list of such resources.

* [Sample Datasets](http://drill.apache.org/docs/sample-datasets/) from Drill documentation.

## TPC-H

Drill includes the [TPC-H](http://www.tpc.org/tpch/) data and queries. Scan the [specification](http://www.tpc.org/tpc_documents_current_versions/pdf/tpc-h_v2.17.1.pdf) for details, especially the ER diagram on page 11 (reproduced below.)

(insert image)

Compared to the TPC-H schema, Drill adds a column prefix of the from "x_":

* customer: c_
* orders: o_
* lineitems: l_

Other notes:

* `TestTpchDistributedConcurrent` tests a variety of TPC-H queries. Look at it for links to the queries and data.
* Queries are in `drill-java-exec/src/test/resources/queries/tpch`.
* Data is available to Drill in ``cp.`tpch/something.parquet` ``
* Data is packaged in `tpch-sample-data-x.y.z.jar`

## FoodMart Analytic Data

Drill ships the [FoodMart](https://github.com/julianhyde/foodmart-data-mysql) data set maintained by Julian Hyde, adapted from the original Microsoft version.

* [Schema](https://github.com/julianhyde/foodmart-data-hsqldb)
