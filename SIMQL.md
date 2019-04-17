## Syntax
SIMQL structured by `FROM` `SELECT` `WHERE` `ORDER` `LIMIT` `GROUP BY` statements.  
in this part to do explain these one by one.  

### FROM
```
users    << tasks  ?> id == $1.assign_user_id
~~TABLE  ~~~JOIN   ~~~~~~~~~~~~ON
```

`FROM` statement structured by `TABLE` `JOIN` `ON` statements.  
`TABLE` is single table name.  
SIMQL queries are minimally composed of only table statements.  
e.q 
```
users

⇣⇣⇣⇣

SELECT * FROM users
```  
