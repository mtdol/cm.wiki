## Basic Operators

### `comma` _a1_ _a2_ -> _any_  
_opdata:_ `0, infix`  
`a1 : any, a2 : any`  
Runs _a1_, discards the results then returns _a2_.

### `,` _a1_ _a2_ -> _pair_  
_opdata:_ `1, infix`  
_aliases:_ `cons`    
`a1 : any, a2 : any`  
Constructs a pair from _a1_ and _a2_.

### `&` _a1_ _a2_ -> _bool_  
_opdata:_ `2, infix`  
_aliases:_ `and`    
`a1 : bool , a2 : bool`  
Logical and.

### `||` _a1_ _a2_ -> _bool_  
_opdata:_ `2, infix`  
_aliases:_ `or`    
`a1 : bool, a2 : bool`  
Logical or.

### `xor` _a1_ _a2_ -> _bool_  
_opdata:_ `2, infix`      
`a1 : bool, a2 : bool`  
Logical xor.

### `$` _a1_ _a2_ -> _string_  
_opdata:_ `2, infix`  
_aliases:_ `cat`         
`a1 : any, a2 : any`  
String concatenation. Implicitly coerces both arguments into strings before appending.

### `>` _a1_ _a2_ -> _bool_  
_opdata:_ `3, infix`  
_aliases:_ `gt`         
`type a1 = a2 : int | float`  
Greater than.

### `<` _a1_ _a2_ -> _bool_    
_opdata:_ `3, infix`  
_aliases:_ `lt`         
`type a1 = a2 : int | float`  
Less than.

### `>=` _a1_ _a2_ -> _bool_   
_opdata:_ `3, infix`  
_aliases:_ `ge`         
`type a1 = a2 : int | float`  
Greater than or equal to.

### `<=` _a1_ _a2_ -> _bool_  
_opdata:_ `3, infix`  
_aliases:_ `le`         
`type a1 = a2 : int | float`  
Less than or equal to.

### `=` _a1_ _a2_ -> _bool_  
_opdata:_ `3, infix`  
_aliases:_ `equal, equals`         
`type a1 = a2 : int | float`  
Number equality.

### `!=` _a1_ _a2_ -> _bool_   
_opdata:_ `3, infix`  
_aliases:_ `not_equal, neq`         
`type a1 = a2 : int | float`  
Number inequality.

### `==` _a1_ _a2_ -> _bool_  
_opdata:_ `3, infix`  
_aliases:_ `eqq`         
`a1 : any, a2 : any`  
General equality.  
This operator will work for all language constructs,
not just numbers.

### `!==` _a1_ _a2_ -> _bool_  
_opdata:_ `3, infix`  
_aliases:_ `neqq`         
`a1 : any, a2 : any`   
General inequality.

### `+` _a1_ _a2_ -> _int_ | _float_  
_opdata:_ `4, infix`  
_aliases:_ `plus`    
`type a1 = a2 : int | float`  
Addition.

### `-` _a1_ _a2_ -> _int_ | _float_  
_opdata:_ `4, infix`  
_aliases:_ `minus`    
`type a1 = a2 : int | float`  
Subtraction.

### `*` _a1_ _a2_ -> _int_ | _float_  
_opdata:_ `5, infix`  
_aliases:_ `star`    
`type a1 = a2 : int | float`  
Multiplication.

### `/` _a1_ _a2_ -> _float_  
_opdata:_ `5, infix`  
_aliases:_ `slash`    
`a1 : float, a2 : float`  
Division.

### `%` _a1_ _a2_ -> _int_  
_opdata:_ `5, infix`  
_aliases:_ `mod`    
`a1 : int, a2 : int`  
Modulo.

### `^` _a1_ _a2_ -> _int_ | _float_ 
_opdata:_ `6, infix`  
_aliases:_ `carret`    
`type a1 = a2 : int | float`  
Exponentiation.

### `::` _a1_ _a2_ -> _any_ 
_opdata:_ `6, infix`  
_aliases:_ `appindex`    
`a1 : hash | list | string, a2 : int | int list | any`  
Applies `index` _a1_ _a2_.

### `:` _a1_ _a2_ -> _any_ 
_opdata:_ `6, infix`  
_aliases:_ `apply`    
`a1 : fun, a2 : any`  
Function application.

### `+` _a1_ -> _int_ | _float_  
_opdata:_ `7, prefix`  
_aliases:_ `plus`    
`a1 : int | float`  
Positive.

### `-` _a1_ -> _int_ | _float_  
_opdata:_ `7, prefix`  
_aliases:_ `minus`    
`a1 : int | float`  
Negative.


## Type Operators

### `type` _a1_ -> _string_  
_opdata:_ `7, prefix`  
`a1 : any`  
Returns the string representation of a value's type.
```
> type 3
"int"
> type true
"bool"
> type (struct S (1,2;))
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

### `struct?` _label_ _v_ -> _bool_  
_opdata:_ `7, prefix`  
`label : variable, v : any`  
Yields `true` if _v_ is a struct of type _label_, else `false`.  
To match any struct type, use `_` as the _label_.  
```
> typedef S1 := a,b;
> typedef S2 := a;
> struct? S1 (struct S1 {list 1|2})
true
> struct? S1 (struct S2 {list 1})
false
> struct? S1 4
false
> struct? _ (struct S1 {list 1|2})
true
> struct? _ (struct S2 {list 1})
true
> struct? _ 4
false
```

## Misc

### `length` _v_ -> _int_  
_opdata:_ `7, prefix`  
`v : string | list`  
Returns the length of v.  