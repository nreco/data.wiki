[Query class](https://github.com/nreco/data/blob/master/src/NReco.Data/Query/Query.cs) represents abstract data query to database. It provides database agnostic way to compose dynamic schema-less queries from C# code.

Main Query elements are:
* Query.Table (represents target table)
* Query.Condition (tree structure that represents query conditions)
* Query.Fields (list of columns to select)
* Query.Sort (list of order by columns)

Query condition might be a single condition ([QConditionNode](https://github.com/nreco/data/blob/master/src/NReco.Data/Query/QConditionNode.cs)):
```
var idCondition = new QConditionNode( new QField("id"), Conditions.Equal, new QConst(1) );
var nameCondition = (QField)"name" == (QConst)"Bob"; // use of operators overloads
```
or compound (and/or) condition:
```
var andGroup = QGroupNode.And( idCondition, nameCondition);
var orGroup = QGroupNode.Or( idCondition, nameCondition);
andGroup = idCondition & nameCondition; // use of '&' operator overload
orGroup = idCondition | nameCondition; // use of '|' operator overload
```
