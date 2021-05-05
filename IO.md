# std.cm -> IO

### `write_string` _s_ -> _void_  
`s : string`  
Prints _s_, then returns void.  
Respects `\n`.  
Use `\\n` to escape `\n`.  

### `read_line` () -> _string_  
Reads a from standard input until a `\n` is found.  

### `read_string` _n_ -> _string_  
`n : int`  
Reads _n_ chars from standard input.  

### `func.print` _v_ -> _any_  
`v : any`  
Allows `@` to be used as a function.   

### `sprint` _a1_ -> _void_  
`a1 : any`  
Prints _a1_ and returns `void`.   

### `pprint` _a1_ -> _void_  
`a1 : any`  
Pretty prints _a1_ and returns `void`.  
_a1_ can be a list or a simple value.  