# NReco.Data Roadmap

## Possible-to-implement features
* DbDataView conditional joins (possibility to generate JOIN only if needed by query)
* Async methods for DbDataAdapter
* DbDataAdapter<T> for POCO models that reuses DbCommands for superior performance.
* RecordSet for loading many records with DbDataAdapter.Select in efficient way (thousands and more)  

If you interested in one of the features above, please add an issue.

## 1.0.0-alpha3 new features (2016-Jul-20)
* DbBatchCommandGenerator: generate SQL statements in a batch (one DbCommand for several statements)
* ability to use DB specific SQL SELECT syntax for optimized data paging (TOP for MS SQL, PostgreSql OFFSET/LIMIT etc) 
* DbDataView: ability to define application-level views (complex SQL queries that accessed like a read-only table)
* example for DbBatchCommandBuilder for 10,000 inserts

## 1.0.0-alpha2 new features (2016-Jul-17)
* simplify DbCommand multiple use for different values with named parameters (QVar)
* DbDataAdapter as simple API for CRUD operations, Insert/Update for POCO models
* mapping query results to typed lists (POCO models) for DbDataAdapter.Select
* .NET Core console app examples for DbCommandBuilder/DbDataAdapter usage 

## 1.0.0-alpha1 features (2016-Jul-16)
* DbCommandBuilder that generates basic SELECT/INSERT/UPDATE/DELETE parametrized sql statements
* ability to customize SQL statement templates (SelectTemplate/InsertTemplate/UpdateTemplate/DeleteTemplate)
* Query structure
* RelexBuilder / RelexParser (relex = "relational expression", like: users(name like "A%")[id] ) 
