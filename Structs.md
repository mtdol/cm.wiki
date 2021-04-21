# Structs

## Constructors

### `typedef` _label_ `:=` _schema_ -> void  
_opdata:_ `0, prefix`  
Allows the creation of structs with the given _label_ and _schema_.  
```
> typedef S := int a, b;
> struct S (1, "3";)
(struct S (1, "3";))
```

### `struct` _label_ _args_ -> _struct_  
_opdata:_ `7, prefix`  
`label : variable, args : list`  
Constructs a `struct` with the type _label_.  

## General

### `schemaof` _label_ -> _string_ _list_  
_opdata:_ `7, prefix`  
`label : variable`  
Returns the _label_'s schema elements as a list.  
```
> typedef S := int a, float b;
> schemaof S
("a", "b";)
```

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