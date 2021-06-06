## Basic Operators

### `@` _a1_ -> _any_  
_opdata:_ `0, prefix`  
_aliases:_ `print`  
`a1 : any`  
String coerces _a1_, prints it, prints a newline then returns the value of _a1_.  
Respects `\n`.  
Use `\\n` to escape `\n`.  

### `comma` _a1_ _a2_ -> _any_  
_opdata:_ `0, infix`  
`a1 : any, a2 : any`  
Runs _a1_, discards the results then returns _a2_.

### `,` _a1_ _a2_ -> _pair_  
_opdata:_ `1, infix`  
`a1 : any, a2 : any`  
Constructs a pair from _a1_ and _a2_.

### `and` _a1_ _a2_ -> _bool_  
_opdata:_ `2, infix`  
`a1 : bool , a2 : bool`  
Logical and.

### `or` _a1_ _a2_ -> _bool_  
_opdata:_ `2, infix`   
`a1 : bool, a2 : bool`  
Logical or.

### `xor` _a1_ _a2_ -> _bool_  
_opdata:_ `2, infix`   
`a1 : bool, a2 : bool`  
Logical xor.  

### `$` _a1_ _a2_ -> _string_  
_opdata:_ `2, infix`        
`a1 : any, a2 : any`  
String concatenation. Implicitly coerces both arguments into strings before appending.  

### `++` _a1_ _a2_ -> _list_  
_opdata:_ `2, infix`        
`a1 : list, a2 : list`  
List concatenation.  
```
> {list 1} ++ {list 2|3}
(1, 2, 3;)
> {list 1|{list 2} ++ {list 3}} ++ {list {list 4}}
(1, (2, 3;), (4;);)
```

### `>` _a1_ _a2_ -> _bool_  
_opdata:_ `3, infix`        
`type a1 = a2 : int | float`  
Greater than.

### `<` _a1_ _a2_ -> _bool_    
_opdata:_ `3, infix`        
`type a1 = a2 : int | float`  
Less than.

### `>=` _a1_ _a2_ -> _bool_   
_opdata:_ `3, infix`   
`type a1 = a2 : int | float`  
Greater than or equal to.

### `<=` _a1_ _a2_ -> _bool_  
_opdata:_ `3, infix`        
`type a1 = a2 : int | float`  
Less than or equal to.

### `=` _a1_ _a2_ -> _bool_  
_opdata:_ `3, infix`      
`type a1 = a2 : int | float`  
Number equality.

### `!=` _a1_ _a2_ -> _bool_   
_opdata:_ `3, infix`     
`type a1 = a2 : int | float`  
Number inequality.

### `==` _a1_ _a2_ -> _bool_  
_opdata:_ `3, infix`  
`a1 : any, a2 : any`  
General equality.  
This operator will work for all language constructs, not just numbers.  

### `!==` _a1_ _a2_ -> _bool_  
_opdata:_ `3, infix`       
`a1 : any, a2 : any`   
General inequality.

### `+` _a1_ _a2_ -> _int_ | _float_  
_opdata:_ `4, infix`  
`type a1 = a2 : int | float`  
Addition.

### `-` _a1_ _a2_ -> _int_ | _float_  
_opdata:_ `4, infix`  
`type a1 = a2 : int | float`  
Subtraction.

### `*` _a1_ _a2_ -> _int_ | _float_  
_opdata:_ `5, infix`  
`type a1 = a2 : int | float`  
Multiplication.

### `/` _a1_ _a2_ -> _float_  
_opdata:_ `5, infix`  
`a1 : float, a2 : float`  
Division.

### `%` _a1_ _a2_ -> _int_  
_opdata:_ `5, infix`  
`a1 : int, a2 : int`  
Modulo.

### `^` _a1_ _a2_ -> _int_ | _float_ 
_opdata:_ `6, infix`  
`type a1 = a2 : int | float`  
Exponentiation.

### `::` _a1_ _a2_ -> _any_  
_opdata:_ `6, infix`    
`a1 : hash | list | string, a2 : int | int list | any`  
Applies `index` _a1_ _a2_.

### `:` _a1_ _a2_ -> _any_  
_opdata:_ `6, infix`  
`a1 : fun, a2 : any`  
Function application.  
```
> defun f (x, y) := x - y
> f:3
lambda
> f:3:4
-1
> (\x,y -> x - y) : 3 : 4
-1 
```

### `:>` _f_ -> _any_  
_opdata:_ `7, prefix`  
`f : fun`  
Applies a null-arg function.  
```
> defun f () := 3
> f:"won't work"
CONTRACT: Attempted to apply argument onto null-arg lambda: f
got: won't work
> :>f
3
```

### `+` _a1_ -> _int_ | _float_  
_opdata:_ `7, prefix`  
`a1 : int | float`  
Positive.

### `-` _a1_ -> _int_ | _float_  
_opdata:_ `7, prefix`   
`a1 : int | float`  
Negative.

### `not` _a1_ -> _bool_  
_opdata:_ `7, prefix`    
`a1 : bool`  
Logical negation.  


## Type Operators

### `typeof` _a1_ -> _string_  
_opdata:_ `7, prefix`  
`a1 : any`  
Returns the string representation of a value's type.
```
> typeof 3
"int"
> typeof true
"bool"
> typeof (struct S (1,2;))
"struct S"
```

### `int?` _a1_ -> _bool_  
_opdata:_ `7, prefix`  
`a1 : any`  
Yields `true` if _a1_ is an integer, else `false`.  

### `float?` _a1_ -> _bool_  
_opdata:_ `7, prefix`  
`a1 : any`  
Yields `true` if _a1_ is a float, else `false`.  

### `bool?` _a1_ -> _bool_  
_opdata:_ `7, prefix`  
`a1 : any`  
Yields `true` if _a1_ is a bool, else `false`.  

### `string?` _a1_ -> _bool_  
_opdata:_ `7, prefix`  
`a1 : any`  
Yields `true` if _a1_ is a string, else `false`.  

### `fun?` _a1_ -> _bool_  
_opdata:_ `7, prefix`  
`a1 : any`  
Yields `true` if _a1_ is a function, else `false`.  

### `list?` _a1_ -> _bool_  
_opdata:_ `7, prefix`  
`a1 : any`  
Yields `true` if _a1_ is a list, else `false`.  

### `pair?` _a1_ -> _bool_  
_opdata:_ `7, prefix`  
`a1 : any`  
Yields `true` if _a1_ is a pair, else `false`.  

### `null?` _a1_ -> _bool_  
_opdata:_ `7, prefix`  
`a1 : any`  
Yields `true` if _a1_ is null, else `false`.  

### `void?` _a1_ -> _bool_  
_opdata:_ `7, prefix`  
`a1 : any`  
Yields `true` if _a1_ is void, else `false`.  

### `eof?` _a1_ -> _bool_  
_opdata:_ `7, prefix`  
`a1 : any`  
Yields `true` if _a1_ is an eof, else `false`.  

## Misc

### `length` _v_ -> _int_  
_opdata:_ `7, prefix`  
`v : string | list | array`  
Returns the length of v.  