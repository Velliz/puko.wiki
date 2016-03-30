Database Access can configure via **Config/db.php** and you can use static **Data.php** class to perform CRUD operations like:
```
Data::To("table name")->Save($arraydata); "insert"
Data::To("table name")->Update($arraywhere, $arraydata); "update"
Data::To("table name")->Delete($arraydata); -> "delete"
Data::From("your query here")->FetchAll(); -> "select"
```