# Meta

### `defined?` _id_ _module_ -> _bool_  
`id : string, module : string`  
Asks if _id_ is defined in _module_.  
```
> def x := 3
> defined? : "x" : :>current_module
true
> defined? : "y" : :>current_module
false
```

### `defined?` _id_ _module_ -> _bool_  
`id : string, module : string`  
Asks if _id_ is defined in _module_.  
```
> def x := 3
> defined? : "x" : :>current_module
true
> defined? : "y" : :>current_module
false
```