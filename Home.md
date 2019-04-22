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
[[more Document|SIMQL]]

## FIMQL
FIMQL language for defining function.  
functions used in SIMQL must be defined in FIMQL

```
define {
  defun succ(x: Number) => Number {
    $add($x, 1)
  }
}

users ?> id == $succ(3)

⇣⇣⇣⇣ apply function

users ?> id == 4
```
[[more Document|FIMQL]]  
[[functions API|API document]]
