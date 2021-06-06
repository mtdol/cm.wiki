## Advanced Operators

### `index` _a1_ _a2_ -> _any_  
_opdata:_ `7, prefix`  
`a1 : string | list | hash | struct, a2 : any`  
Indexes _a1_ with _a2_.  

_a1_ can be either a string, list, hash, array, or struct:  
1. If _a1_ is a string or list, then _a2_ must either be an integer
representing an index,  
or it must be a list of two indexes representing
a slice of the list/string.  
2. If _a1_ is an array, then _a1_ must be an int.  
3. If _a1_ is a hash, then _a2_ is the key to the hash.  
4. If _a1_ is a struct, then _a2_ is a variable representing a schema element of the struct.   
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
> appl (\x,y,z -> x - y - z) {list 1|2|3}
-4
> appl (\() -> 3) {list}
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


### `defined?` _id_ _module_ -> _bool_  
_opdata:_ `7, prefix`  
`id : string, module : string`  
Asks if _id_ is defined in _module_.  
```
> def x := 3
> defined? "x" :>current_module
true
> defined? "y" :>current_module
false
> let y := 3 in defined? "y" :>current_module
true
```

### `local.defined?` _id_ -> _bool_  
_opdata:_ `7, prefix`  
`id : string`  
Asks if _id_ is defined in the local context (defined through `let`.)  
```
> def x := 3
> local.defined? "x"
false
> let y := 3 in local.defined? "y"
true
```

### `params.defined?` _id_ -> _bool_  
_opdata:_ `7, prefix`  
`id : string`  
Asks if _id_ is defined in the params context (defined through `param`.)  
```
> def x := 3
> params.defined? "x"
false
> param y := 3 in params.defined? "y"
true
```

### `global.defined?` _id_ _module_ -> _bool_  
_opdata:_ `7, prefix`  
`id : string, module : string`  
Asks if _id_ is defined in the global context of _module_.    
```
> def x := 3
> global.defined? "x" :>current_module
true
> let y := 3 in global.defined? "y" :>current_module
false
```

### `internal_op` _a1_ _a2_ -> _any_  
_opdata:_ `7, prefix`  
`a1 : string, a2 : list`  
Invokes special operators that don't deserve their own keywords such as `regex` and `make_hash`.  

This is for use only in the standard library and should not be considered stable.  