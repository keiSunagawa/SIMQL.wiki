This language is structured by two mini language, these name is SIMQL and FIMQL.  

## SIMQL
SIMQL language for assembling a query.  
this language has same statement to SQL.  

```
users :> id name ?> age >= 18

⇣⇣⇣⇣ parse to

users      :> id name  ?> age >= 18 
~~~~FROM   ~~~SELECT   ~~~~~~~WHERE

⇣⇣⇣⇣ transpile for

SELECT id, name FROM users WHERE age >= 18
```
[more Document](./)  

## FIMQL
FIMQL language for defining function.  
Can be used function to SIMQL query,  from defined in FIMQL.

[more Document](./)  