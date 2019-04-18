## Types
- Number  
literal: `100, 10.2, -23`  
standard number. allowed floating-point and negate operator.  
FIMQL hasn't sized number like other language.  

- String  
literal: `"Hello."`  
A UTF‐8 character sequence.  

- Boolean  
literal: `true, false`  

- Symbol  
literal: `name, work, content`  
symbol type common uses for column name or table name.  

- Raw
literal: ``` $`COUNT(*)` ```  

- Expr  
literal: `q{ status == "active" }`  
Expr type is query parts.  
q syntax( `q{...}` ) is the only way to writing query in FIMQL.  
all type can return as Expr type.  
e.g.  
```
defun f(x: Number) => Expr {
  $x // type Expr, actual Number. but compile success.
}
```

- Function  
literal:  
```
(x: String) => Boolean {
   ...
}
(n1: Number, n2: Number) => Number {
   ...
}
```
type signature:  
```
String => Boolean
Number => Number => Number
(String => Number) => Expr
```
