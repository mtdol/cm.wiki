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
> let y := 3 in defined? : "y" : :>current_module
true
```

### `local.defined?` _id_ -> _bool_  
`id : string`  
Asks if _id_ is defined in the local context (defined through `let`.)  
```
> def x := 3
> local.defined? : "x"
false
> let y := 3 in local.defined? : "y"
true
```

### `params.defined?` _id_ -> _bool_  
`id : string`  
Asks if _id_ is defined in the params context (defined through `param`.)  
```
> def x := 3
> params.defined? : "x"
false
> param y := 3 in params.defined? : "y"
true
```

### `global.defined?` _id_ _module_ -> _bool_  
`id : string, module : string`  
Asks if _id_ is defined in the global context of _module_.    
```
> def x := 3
> global.defined? : "x" : :>current_module
true
> let y := 3 in global.defined? : "y" : :>current_module
false
```