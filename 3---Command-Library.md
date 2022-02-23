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
Take a value between the two. 

First parameter table, second the field, third the value1, fourth the value 2, fifth if it is a list (fetchAll) or not (fetch).

You can use in do fifth= true, false or 1, 0.

`<?php $DBconnect->getBet("table", "field", "value1", "value2", true); ?>`

## getMax
Get the maximum value with a condition.

First parameter table, second the field to compare, third the field, fourth the value.

`<?php $DBconnect->getMax("table", "fieldcompare", "field", "value"); ?>`

## getMin
Get the minimum value with a condition.

First parameter table, second the field to compare, third the field, fourth the value.

`<?php $DBconnect->getMin("table", "fieldcompare", "field", "value"); ?>`

## getCount
Count how many you have with one condition.

First parameter table, second the field to compare, third the field, fourth the value.

`<?php $DBconnect->getCount("table", "fieldcompare", "field", "value"); ?>`

## getSum
Take the sum with one condition.

First parameter table, second the field to compare, third the field, fourth the value.

`<?php $DBconnect->getSum("table", "fieldcompare", "field", "value"); ?>`

## getAvg
Get the average value with a condition.

First parameter table, second the field to compare, third the field, fourth the value.

`<?php $DBconnect->getAvg("table", "fieldcompare", "field", "value"); ?>`

## getLike
Performs a search for the data that.

First parameter table, second the field, third the valuelike, fourth the if it is a list (fetchAll) or not (fetch), fifth and to know where the search begins, if it begins, ends or contains .

You can use in do fourth = true, false or 1, 0.

You can use in do fifth = 0 or 1 or true and false. // 0 = %like% - 1 = like% or %like

`<?php $DBconnect->getLike("table", "field", "valuelike", true, true); ?>`

## add
Add to database.

The first parameter is array or array of objects with all the data, second the table.

`<?php $DBconnect->add($dataObjorArray, "table"); ?>`

## edit
Add to database.

The first parameter is array or array of objects with all the data, second the field that will get the information, third the table.

`<?php $DBconnect->edit($dataObjorArray, "field", "table"); ?>`

## del
Delete to database.

The first parameter is the table, second the field that will get the information, third the value.

`<?php $DBconnect->del("table", "field", "value"); ?>`