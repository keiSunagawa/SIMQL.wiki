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

- List  
literal: `nil<String>`  
List type is Linked List.  
this type make from `$cons` function.
  ```
  $cons(3, $cons(2, $cons(1, nil<Number>)))
  ```
  use `nil<T>` terminate List. `nil<T>` 's Generics is List elements type.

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
  Function type is must take one args.  
  function literal with two or more arguments is replaced one args function,  
  this function return function type.  
  ```
  (n1: Number, n2: Number) => Number {
     $add($n1, $n2)
  }

  ⇣⇣⇣⇣ like

  (n1: Number) => Number => Number {
    (n2: Number) => Number {
      $add($n1, $n2)
    }
  }
  ```
## Definition
can define to functions and constants for use in SIMQL query.  
these must writed in `define` block.  
```
define {
  const ...
  defun ...
}
```

### const  
[wip] un implements.

### defun  
```
defun mul_three(x: Number) => Number {
  let y = 3
  $mul($x, $y)
}
```
defun is symbol for define to function.
function body is composed by some `let` bind and return value.  
- let  
`let` symbol do binding value to variable.  

- Generics  
FIMQL function can use Generics.
how to define it, attach `<T>`  on before parameter list.
( `T` is any UPPER CASE symbol.)  
define Generics symbol can using parameter type or body.  
  ```
  defun my_eq<T>(a: T, b: T) => Boolean {
    ...
  }
  ```
  applying an args, type of `T` is decide.  
  ```
  $my_eq(1, 2) // = my_eq(a: Number, b: Number) => Boolean
  ```

## Architecture  
### evaluation strategy  
FIMQL evaluation strategy is lazy evaluation.  
`if` statement is function on FIMQL.  ( `$if<T>(cond: Boolean, then: T, else: T)` )  
  ```
  let succ = (a: Number) => Number {
    a + 1
  }
  $if($cond, $suuc(1), $suuc(2))
  ```
  when FIMQL used strict evaluation, evaluated for both, `then` and `else`. that is unnecessary cost.  
  other, various statement is a function, in FIMQL.  