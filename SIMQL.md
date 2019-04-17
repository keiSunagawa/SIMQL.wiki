## Statements
SIMQL composed by `FROM` `SELECT` `WHERE` `ORDER` `LIMIT` `GROUP BY` statements.  
in this part to do explain these, one by one.  

### FROM
```
users    << tasks  ?> id == $1.assign_user_id
~~TABLE  ~~~JOIN   ~~~~~~~~~~~~~~~~~~~ON~~~~
```

`FROM` statement composed by `TABLE` `JOIN` `ON` statements.  
`TABLE` is single table name.  
SIMQL queries are minimally composed of only table statements.  
i.e.  
```
users

⇣⇣⇣⇣

SELECT * FROM users
```  

`JOIN` `ON` is  right table name and join conditions.  
`<<` is `LEFT OUTER JOIN` symbol. if hope you `INNNER JOIN`, `><` symbol use.
```
users << tasks

⇣⇣⇣⇣

FROM users LEFT JOIN tasks 
---
users >< tasks

⇣⇣⇣⇣

FROM users INNER JOIN tasks 
```
condition syntax ( `?> ...` )explain on `WHERE` part.

`JOIN` `ON` can repeat many.
```
cats << cats ?> parent_id == $1.id >< breed ?> $1.breed_id == $2.id << popularity ?> $3.breed_id == $2.id
```

### SELECT
```
users :> id name age
      ~~~~~~SELECT~~
```
`SELECT` statement is sequenced column names.  
can be used accessor symbol( `\$[0-9]` ) in column name.
accessor symbol is decoded to table name, with index number position.
```
users << tasks ?> ... :> $0.name $1.title

⇣⇣⇣⇣

SELECT users.name, tasks.title FROM users LEFT JOIN tasks ON ...
```
(index is `0` started.)  
if no select statement, transpile to `SELECT *` .  

### WHERE
```
users ?> age >= 18 && team_id != null 
      ~~~~~~~~WHERE~~~~~~~~~~~~~~~~~~
```
`WHERE` statement is search conditions.  
can be used operators `==` `!=` `>=` `<=` `>` `<` and logical operators `&&` `||`.  
`<column> == null` and `<column> != null` replace `IS NULL` and `IS NOT NULL` in transpile time.  

### ORDER
[wip]  
order statement unstable.  
only write example. 
```
users \> age

⇣⇣⇣⇣

SELECT * FROM users ORDER BY age ASC
---
users /> age

⇣⇣⇣⇣

SELECT * FROM users ORDER BY age DESC

```

### LIMIT
```
users @ 10 - 5
      ~~~LIMIT
```
`LIMIT` statement composed limit number( `@ n` ) and offset number( `- n` ).
offset number is optional.  
```
users @ 10
⇣⇣⇣⇣

SELECT * FROM users LIMIT 10
---
users @ 10 - 5
⇣⇣⇣⇣

SELECT * FROM users LIMIT 10 OFFSET 5
```

### GROUP BY
[wip]  
un implements.

## Call and Raw
Call and Raw is special syntax, can apply each place.

### Call
```
users :> $c(id) ?> $like(name, "k")
         ~Call~    ~~~Call~~~~~~~~~~
```
`Call` is function call, from FIMQL definition functions.  
function is return query parts.  
```
users :> $c(id) ?> $like(name, "k")

⇣⇣⇣⇣

users :> $`COUNT(?)`(id) ?> $`? LIKE(?)`(name, "%k%")
```

### Raw
```
users :> $`COUNT(?)`(id) ?> $`EXISTS (SELECT * FROM them WHERE id == users.team_id)`
         ~~Raw~~~~~~~~~~    ~~~~Raw~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
```
`Raw` is can write raw SQL.  
`Raw` syntax take args and apply place holder.  
```
users :> $`COUNT(?)`(id)

⇣⇣⇣⇣

SELECT COUNT(id) FROM users
```

## Sub Query
[wip]  
un implements.
