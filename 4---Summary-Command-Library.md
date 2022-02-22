### getList => List all of the table
`$DBconnect->getList("table", false);`
### getSQL => Pass all sql code
`$DBconnect->getSQL("SQL Command", false));`
### getIn => Get all field data with the same value as requested.
`$DBconnect->getIn("table", "id" ,"3", false);`
### getInAll => Get all data from field where value (operation).
`$DBconnect->getInAll("table", "id", ">" ,"3", true);`
### getBet => Takes a value between the two.
`$DBconnect->getBet("table", "id", "5" ,"8", true);`
### getMax => Get the maximum value with a condition.
`$DBconnect->getMax("table", "age", "status", "1");`
### getMin => Get the Minimum value with a condition.
`$DBconnect->getMin("table", "age", "status", "1");`
### getCount => Count how many you have with one condition.
`$DBconnect->getCount("table", "id", "status", "1"));`
### getSum => Take the sum with one condition.
`$DBconnect->getSum("table", "id", "status", "1");`
### getAvg => Get the average value with a condition.
`$DBconnect->getAvg("table", "id", "status", "1");`
### getLike => Performs a search for the data that.
`$DBconnect->getLike("table", "namefield", "Maick", "true", 0);`
### add => Add to database.
`$DBconnect->add( $objorarr , "table");`
### edit => Edit in the database.
`$DBconnect->edit($objorarr , "id", "table");`
### del => Delete in database.
`$DBconnect->del("table", "id", 4);`
