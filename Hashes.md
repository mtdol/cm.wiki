## Basics

### `make_hash` _lst_ -> _hash_  
_opdata:_ `7, prefix`  
`lst : list | hash`  
Creates a hashmap.  
  
`lst = ()`  
    creates an immutable hashmap  
`lst = {list "immutable"}`  
    creates an immutable hashmap  
`lst = {list "mutable"}`  
    creates an mutable hashmap  
`lst = {list arg1 | arg2} where arg1 = "mutable" | "immutable", arg2 : fun`  
    creates a hashmap of arg1 type, and uses arg2 to handle hashref failures  
`lst : hash`  
    clones the given hash, returning a deep copy.  

### `hash_set` _h_ _v1_ _v2_ -> _hash_  | _void_
_opdata:_ `7, prefix`  
`h : hash, v1 : any, v2 : any`  
If _h_ is immutable then returns a new hashmap with the new mapping _v1_ -> _v2_.  
If _h_ is mutable then maps _v1_ -> _v2_ in _h_ and yields _void_.

### `hash_ref` _h_ _v_ -> _any_  | _error_
_opdata:_ `7, prefix`  
`h : hash, v : any`  
References _v_ in _h_.  
If _v_ cannot be found, a `HASHREF` exception is thrown, unless the user has already
set a reference exception handler in the hash constructor.

### `hash_ref_check` _h_ _v_ _f_ -> _any_  
_opdata:_ `7, prefix`  
`h : hash, v : any, f : fun`  
References _v_ in _h_ using _f_ as a handler if _v_ cannot be found.  
Overrides the hash constructor's handler.  

### `hash_has_key?` _h_ _key_ -> _bool_  
_opdata:_ `7, prefix`  
`h : hash, key : any`  
Returns `true` if _key_ is a mapped key in _h_ else `false`.  


### `hash_keys` _h_ -> _any_ _list_  
_opdata:_ `7, prefix`  
`h : hash`  
Returns a list of zero or more keys from hash _h_.  

### `hash_values` _h_ -> _any_ _list_  
_opdata:_ `7, prefix`  
`h : hash`  
Returns a list of zero or more values from hash _h_.  

### `hash_to_list` _h_ -> _any_ _pair_ _list_  
_opdata:_ `7, prefix`  
`h : hash`  
Returns a list of zero or more key, value pairs from hash _h_ in no particular order.  
```
> def h := make_hash {list "mutable"}
> hash_set h 0 "a"
> hash_set h "b" 1
> hash_to_list h
((b, 1), (0, a);)
```

## Types

### `hash?` _v_ -> _bool_  
_opdata:_ `7, prefix`  
`v : any`  
Yields `true` if v is a hash, else `false`.  

### `mutable_hash?` _v_ -> _bool_  
_opdata:_ `7, prefix`  
`v : any`  
Yields `true` if v is a mutable hash, else `false`.  

## Utilities

### `list_to_hash` _ms_ -> _immutable hash_  
`ms : list`  
Turns a list of pairs into an immutable hash.  
```
> def h := list_to_hash:{list "a", 1 | "b", 2}
> h::"a"
1
> h::"b"
2
```

### `list_to_mutable_hash` _ms_ -> _mutable hash_  
`ms : list`  
Turns a list of pairs into a mutable hash.  