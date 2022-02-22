## Start to Project
For it to work and extremely important to add this command, you can use (requeri, requeri_once, include, include_once).

`<?php include("ProjectPath/CRUD_PHP/crud.php"); ?>`
## $DBconnect
Responsible for connecting to your database.

## getList
List everything from a table.
 
First parameter is the table and second if it is a list (fetchAll) or not (fetch).

You can use in do second = true, false or 1, 0.

`<?php $DBconnect->getList("table", true); ?>`
## getSQL
Insert the sql command manually without parameters.
 
First parameter sql and second if it is a list (fetchAll) or not (fetch).

You can use in do second = true, false or 1, 0.

`<?php $DBconnect->getSQL("Select * from table where field = 'value'", false); ?>`
## getIn
Takes all the data that are in the field the equal data.
 
First parameter table, second the field, third the value and fourth if it is a list (fetchAll) or not (fetch).

You can use in do fourth = true, false or 1, 0.

`<?php $DBconnect->getIn("table", "field" ,"value", false); ?>`
## getInAll
Takes all the data that are in the field the equal data.
 
First parameter table, second the field, third the operator (<(smaller)>(larger)=(equal)<>(different)), fourth the value, fifth if it is a list (fetchAll) or not (fetch).

You can use in do fifth= true, false or 1, 0.

`<?php $DBconnect->getInAll("table", "field", ">","value", true); ?>`

## getBet
## getMax
## getMin
## getCount
## getSum
## getAvg
## getLike
## add
## edit
## del


