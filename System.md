# std.cm -> System

## Macros

### `win{}` `{}`
Only defined if the current system is windows.  

### `mac{}` `{}`
Only defined if the current system is macosx.  

### `unix{}` `{}`
Only defined if the current system is unix.  

## File-system ops

### `cd2` _s_ -> _void_ | _error_  
`s : string`
Only cds if the directory _s_ exists, else throws a `SYSTEM` exception.  

### `lsc` () -> _void_  
Pretty prints the contents of the current directory.  

### `cdc` () -> _void_  
Prints the current directory.  

### `catf` _f_ -> _void_  
`f : string`  
Pretty prints the contents of a file.  