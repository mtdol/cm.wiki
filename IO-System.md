## IO
### `@` _a1_ -> _any_  
_opdata:_ `0, prefix`  
_aliases:_ `print`  
`a1 : any`  
String coerces _a1_, prints it, prints a newline then returns the value of _a1_.  
Respects `\n`.  
Use `\\n` to escape `\n`.  

### `write_string` _a1_ -> _void_  
_opdata:_ `7, prefix`   
`a1 : string`  
Prints _a1_, then returns void.  
Respects `\n`.  
Use `\\n` to escape `\n`.  

### `read_line` () -> _string_  
_opdata:_ `0, no_args`     
Reads a from standard input until a `\n` is found.  

### `read_string` _n_ -> _string_  
_opdata:_ `7, prefix`     
Reads _n_ chars from standard input.  

## File ops
### `getlinesf` _file_ -> _string_ _list_  
_opdata:_ `7, prefix`   
`file : string`  
Returns the lines in _file_ as a list of strings.

### `writestrf` _v_ _file_ -> _void_  
_opdata:_ `7, prefix`   
`v : string, file : string`  
Writes _v_ to _file_, clearing out the file if it already exists.

### `appendstrf` _v_ _file_ -> _void_  
_opdata:_ `7, prefix`   
`v : string, file : string`  
Writes _v_ to _file_, appending to the file if it already exists.

## System
### `system_type` () -> _string_   
_opdata:_ `0, no_args`   
Returns the type of the system, either `"windows"`, `"macosx"`, or `"unix"`.   

### `ls` _dir_ -> _string_ _list_    
_opdata:_ `7, prefix`   
`dir : string`  
Returns the contents of the active directory as a string list.

### `cd` _dir_ -> _string_ | _void_    
_opdata:_ `7, prefix`   
`dir : string`  
Returns the active directory if _dir_ is "", else sets the active directory to _dir_.  
Does not access the file-system.

### `cp` _dir1_ _dir2_ -> _void_    
_opdata:_ `7, prefix`   
`dir1 : string, dir2 : string`  
Copies _dir1_ to _dir2_.

### `mv` _dir1_ _dir2_ -> _void_    
_opdata:_ `7, prefix`   
`dir1 : string, dir2 : string`  
Moves _dir1_ to _dir2_.

### `rm` _dir_ -> _void_    
_opdata:_ `7, prefix`   
`dir : string`  
Removes _dir_.

### `mkdir` _dir_ -> _void_    
_opdata:_ `7, prefix`   
`dir : string`  
Creates the directory _dir_.

### `file_exists?` _file_ -> _bool_    
_opdata:_ `7, prefix`   
`file : string`  
Returns whether the file _file_ exists.

### `dir_exists?` _dir_ -> _bool_    
_opdata:_ `7, prefix`   
`dir : string`  
Returns whether the directory _dir_ exists.

### `system` _request_ -> _bool_   
_opdata:_ `7, prefix`   
`request : string`  
Runs the _request_ using `cmd` if on windows or `bash` if on linux.  
Returns `true` if the request ran successfully, else `false`.

### `sysres` _request_ -> _string_   
_opdata:_ `7, prefix`   
`request : string`  
Runs the _request_ using `cmd` if on windows or `bash` if on linux.  
Returns the result of the request.