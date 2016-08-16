# NReco.Data Roadmap

## Possible-to-implement features
See [issues list](https://github.com/nreco/data/issues) for features/enhancements that may be implemented in the future. 

If you interested in a new feature please add an issue to discuss it.

## 1.0.0-alpha4 new features (2016-Aug-15)
* DbDataAdapter Insert/Update signature changed to accept `IDictionary<string,object>`
* a lot of internal changes required for RecordSet support
* introduced RecordSet structure (lightweight alternative to DataTable for .NET Core) 
* implemented efficient `DbDataAdapter.Select().ToRecordSet()` and `DbDataAdapter.Update(RecordSet)` 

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
