### getList => List all of the table
`$DBconnect->getList("table", false);`
### getSQL => Pass all sql code
`$DBconnect->getSQL("SQL Command", false));`
### getIn => Get all field data with the same value as requested.
`$DBconnect->getIn("table", "id" ,"3", false);`
### getInAll => Get all data from field where value (operation).
`$DBconnect->getInAll("table", "id", ">" ,"3", true);`

//PEgar entre valores
`var_dump($conectar->getBet("tbl_categories", "id_category", "5" ,"8", true));`

//PEgar valor Maximo
`var_dump($conectar->getMax("tbl_categories", "id_category", "status", "1"));`

//PEgar valor Minimo
`var_dump($conectar->getMin("tbl_categories", "id_category", "status", "1"));`

//PEgar valor Contagem
var_dump($conectar->getCount("tbl_categories", "id_category", "status", "1"));
echo "<br/><br/>";
//PEgar valor Soma
var_dump($conectar->getSum("tbl_categories", "id_category", "status", "1"));
echo "<br/><br/>";
//PEgar a Media
var_dump($conectar->getAvg("tbl_categories", "id_category", "status", "1"));
echo "<br/><br/>";
//PEgar a o que tiver com 
var_dump($conectar->getLike("tbl_categories", "descricao", "es", "true", 0));
echo "<br/><br/>";
//Envia dados
$dadosarray = array(
    "descricao" => "Descricao",
    "valor" => "10.60",
    "status" => "1"
);
$conectar->add($dadosarray , "tbl_categories");
//Edita dados
$dadosed = array(
    "id_category" => "2",
    "descricao" => "Editado",
    "valor" => "10.00",
    "status" => "0"
);
$conectar->edit($dadosed , "id_category", "tbl_categories");
//Del dados
$conectar->del("tbl_categories", "id_category", 4);
