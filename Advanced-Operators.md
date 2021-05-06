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

### `internal_op` _a1_ _a2_ -> _any_  
_opdata:_ `7, prefix`  
`a1 : string, a2 : list`  
Invokes special operators that don't deserve their own keywords such as `regex` and `make_hash`.  

This is for use only in the standard library and should not be considered stable.  