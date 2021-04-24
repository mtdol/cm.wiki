## Advanced Operators

### `index` _a1_ _a2_ -> _any_  
_opdata:_ `7, prefix`  
`a1 : string | list | hash | struct, a2 : any`  
Indexes _a1_ with _a2_.  

_a1_ can be either a string, list, hash, or struct:  
1. If _a1_ is a string or list, then _a2_ must either be an integer
representing an index,  
or it must be a list of two indexes representing
a slice of the list/string.  
2. If _a1_ is a hash, then _a2_ is the key to the hash.  
3. If _a1_ is a struct, then _a2_ is a variable representing a schema element of the struct.   
```
> index "abc" 1
b
> index "abc" {list 0|1}
a
> index "abc" {list 0|2}
ab
> index {list 1|2|3} {list 0|2}
(1, 2;)
> index (hash_set (make-hash ()) "a" 3) "a"
3
> typedef S := int a, b;
> index (struct S {list 3 | 4}) b
4
``` 

### `appl` _f_ _lst_ -> _any_  
_opdata:_ `7, prefix`  
`f : fun, lst : list`  
Applies all of the arguments in _lst_ onto _f_.
```
> appl (lambda x, y, z := x - y - z) {list 1|2|3}
-4
```  

### `eval` _str_ -> _any_ list  
_opdata:_ `7, prefix`  
`str : string`  
Evaluates the statements contained in the string _str_ and returns a list representing
the results of each statement.
```
> eval "1 + 2."
(3;)
> eval "1 + 2. \"abc\" $ \"d\"."
(3, "abcd";)
```  

### `evalxp` _str_ -> _any_  
_opdata:_ `7, prefix`  
`str : string`  
Evaluates the expresson contained in the string _str_ and returns the result.
```
> evalxp "1 + 2"
3
```  

### `error` _e_ -> _error_  
_opdata:_ `7, prefix`  
`e : string | string list`  
Throws an exception.  
_e_ can either be a single string or a list of two strings.  
The first argument is the type of the error, the second is the error message.  
If no type is given, the type is "GENERIC".
```
> error "my message"
GENERIC: my message

> error {list "MY_TYPE" | "my message"}
MY_TYPE: my message
```  

### `gensym` _prefix_ -> _string_  
_opdata:_ `7, prefix`  
`prefix : string`  
Creates a fresh string with the given prefix that has not been gensym'd before.
```
> gensym "a_"
a_0
> gensym "a_"
a_1
> gensym "b_"
b_2
> gensym ""
3
```  

### `var` _label_ -> _variable_  
_opdata:_ `7, prefix`  
`label : string`  
Constructs a variable of the given name _label_.  
Any non-empty string can be used as a variable name using this constructor.  
```
> def var "a" := 1
> a
1
> var "a"
1
---------
> def var ":b" := 3
> var ":b"
3
> def str := gensym "v"
> def var str := 4
> var str
4
```  

### `defined?` _label_ -> _bool_  
_opdata:_ `7, prefix`  
`label : string`  
Returns `true` if the var of the given name has not yet been defined, else `false`.
```
> defined? "a"
false
> def a := 3
> defined? "a"
true
```  

### `random` _lst_ -> _int_ | _float_ | _void_  
_opdata:_ `7, prefix`  
`lst : list`  
Returns a randomly generated number.  

_match lst_  
| `()` -> random float between 0 and 1  
| `(i;)` when `i` > 0 -> random int between 0 and `i`  
| `(n1, n2;)` when `n2` > `n1` -> random int between `n1` and `n2`  
| `("seed", k;)` when `k` < 2^31 - 1 -> seeds the number generator with `k` and returns `void`  

### `when` _expr1_ _expr2_ -> _any_  
_opdata:_ `0, infix`  
`expr1 : match_expr, expr2 : bool`  
Match operator.  
Only matches when _expr2_ evaluates to `true`.  
Can only be used in match exprs.  
```
> match 3 | a when even?:a -> a - 1 | a when odd?:a -> a + 1 end
4
```

### `?` _label_ _func_ -> _any_  
_opdata:_ `7, prefix`  
`label : variable, func : (any -> bool)`  
Match operator.  
Guard operator.    
Only matches when a value applied onto _func_ evaluates to `true`.  
Can only be used in match exprs and guard exprs.  
```
> match 3 | ? a even? -> a - 1 | ? a odd? -> a + 1 end
4
> def ? x odd? := 3
3
> def ? x odd? := 4
CONTRACT: Received type "int" for var x but expected a value matching function odd?.
```

### `...`  
_opdata:_ `0, no_args`  
List match operator. Used only in match-exprs.  
Matches a series of items consed together and returns them as a list.  
```
> match 1,2,3 | a, ... -> a end
(1, 2, 3;)
> match 1,2,3 | a, b, ... -> b, a; end
((2, 3;), 1;)
> match 1,2,3; | a, ...; -> a end
(1, 2, 3;)
> match 1,2,3; | a, ..., b; -> a, b; end
((1, 2;), 3;)
> match 1, (struct S (2,3;)), 4, 5; | a, (struct S (b, ...;)), c, ...; -> a, b, c; end
(1, (2, 3;), (4, 5;);)
```