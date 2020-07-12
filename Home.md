Welcome to the TpchData wiki!

The TPC-H 3NF datamodel
The datamodel that I have created from analyzing the physical tables is shown below. This a typical order entry system that has two transaction tables (Order and LineItem) and multiple Master data tables Region, Nation, Customer, Supplier and PartSup. PartSup is n:m table between Supplier and Part, probably because a supplier can deliver multiple parts and a part can be delivered by multiple suppliers.
![](http://bifuture.blogspot.com/2012/09/using-tpc-h-benchmark.html)

  

The TPC-H dimensional datamodel
This paragraph explains a possible design of a dimensional datamodel. The dimensional datamodel itself is a derivative of the TPC-H datamodel where the structure of the database has been transformed into a star schema, also dropping columns. The dimensional datamodel aligns with the advise and practices considered optimal by Kimball.

![](http://bifuture.blogspot.com/2012/09/using-tpc-h-benchmark.html)



There are two Star Schema Benchmark papers that I have been able to access & use
