# std.cm -> hashmap

## Constructors

### `make_hash` _bs_ -> _immutable_hash_  
`bs : pair list`  
Creates a new immutable hashmap with the bindings _bs_.  

### `make_mutable_hash` _bs_ -> _mutable_hash_  
`bs : pair list`  
Creates a new mutable hashmap with the bindings _bs_.  

### `handler.make_hash` _bs_ _handler_ -> _immutable_hash_  
`bs : pair list, handler : fun`  
Creates a new immutable hashmap with the bindings _bs_ and the reference failure handler _handler_.  

_handler_ is called whenever there is a `hash_ref` failure by default.  

### `handler.make_mutable_hash` _bs_ _handler_ -> _mutable_hash_  
`bs : pair list, handler : fun`  
Creates a new mutable hashmap with the bindings _bs_ and the reference failure handler _handler_.  

### `clone_hash` _h_ -> _hash_  
`h : hash`  
Creates a deep copy of hash _h_.  

## Basics

### `hash_set` _h_ _key_ _value_ -> _hash_  | _void_
`h : hash, key : any, value : any`  
If _h_ is immutable then returns a new hashmap with the new mapping _key_ -> _value_.  
If _h_ is mutable then maps _key_ -> _value_ in _h_ and yields _void_.

### `hash_ref` _h_ _key_ -> _any_  | _error_
`h : hash, key : any`  
References _key_ in _h_.  
If _key_ cannot be found, a `HASHREF` exception is thrown, unless the user has already
set a reference exception handler in the hash constructor.

### `handler.hash_ref` _h_ _key_ _handler_ -> _any_  
`h : hash, key : any, handler : fun`  
References _key_ in _h_ using _handler_ as a handler if _key_ cannot be found.  
Overrides the hash constructor's handler.  

### `hash_has_key?` _h_ _key_ -> _bool_  
`h : hash, key : any`  
Returns `true` if _key_ is a mapped key in _h_ else `false`.  

### `hash_keys` _h_ -> _any_ _list_  
`h : hash`  
Returns a list of zero or more keys from hash _h_.  

### `hash_values` _h_ -> _any_ _list_  
`h : hash`  
Returns a list of zero or more values from hash _h_.  

### `hash_to_list` _h_ -> _any_ _pair_ _list_   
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
`v : any`  
Yields `true` if v is a hash, else `false`.  

### `mutable_hash?` _v_ -> _bool_  
`v : any`  
Yields `true` if v is a mutable hash, else `false`.  

## Utilities

### `list_to_hash` _ms_ -> _immutable_hash_  
`ms : list`  
Turns a list of pairs into an immutable hash.  
```
> def h := list_to_hash:{list "a", 1 | "b", 2}
> h::"a"
1
> h::"b"
2
```

### `list_to_mutable_hash` _ms_ -> _mutable_hash_  
`ms : list`  
Turns a list of pairs into a mutable hash.  