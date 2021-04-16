# std.cm -> Hashmap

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