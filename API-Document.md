## Calculation
- `add(a: Number, b: Number) => Number`  
addition.

- `sub(a: Number, b: Number) => Number`  
subtraction.  

- `mul(a: Number, b: Number) => Number`  
multiplication.  

- `div(a: Number, b: Number) => Number`  
division.  

- `csc(a: String, b: String) => String`
concat string.  
  ```
  $cst("Hello ", "World") // => "Hello World"
  ```

- `csm(a: Symbol, b: Symbol) => Symbol`
concat symbol.  
  ```
  $cst(hello, world) // => helloworld
  ```

- `eq<T>(a: T, b: T) => Boolean`  
check equivalent.  

- `not(bool: Boolean) => Boolean`  
negate boolean.  

## List
- `cons<T>(x: T, xs: List<T>) => List<T>`  
add head `x` on `xs` .

- `fold<A, B>(xs: List<A>, init: B, f: B => A => B) => B`  
folding `xs` .  
```
let xs = $cons(1, $cons(2, $cons(3, nil<Number>)))
let f = (acm: Number, x: Number) => Number {
          $add($acm, $x)
        }
$fold($xs, 0, $f)
```

## Control
- `if<T>(cond: Boolean, then: T, else: T)`  
if cond is true, evalute `then` argument. else `else` argument.  

## Develop
- `dbg<T>(value: T)`  
print value to standard output.  

## Predef
please see [file.](https://github.com/keiSunagawa/SIMQL/blob/master/simql/predef.smql). 