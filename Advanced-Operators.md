## Advanced Operators

### `index` _a1_ _a2_ -> _any_  
_opdata:_ `7, prefix`  
`a1 : string | list | hash, a2 : any`  
Indexes _a1_ with _a2_.  
_a1_ can be either a string, list, or hash.  
If _a1_ is a string or list, then _a2_ must either be an integer
representing an index, or it must be a list of two indexes representing
a slice of the list/string. 
If _a1_ is a hash, then _a2_ is the key to the hash. 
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
``` 