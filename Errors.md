# Errors

### `typedef` _Error_ `:=` _id_ _message_  
`id : string, message : string`  
Error struct returned by `error` and `id.error`.  

### `error` _message_   
`message : string`  
Raises a `GENERIC` error with message _message_.  
```
> error : "my message"
GENERIC: my message
```

### `id.error` _id_ _message_   
`id : string, message : string`  
Raises an error with id _id_ and message _message_.  
```
> id.error : "MY_TYPE" : "my message"
MY_TYPE: my message
```  