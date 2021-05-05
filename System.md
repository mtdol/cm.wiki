# std.cm -> System

## Macros

### `windows{}` `{}`
Only defined if the current system is windows.  

### `macosx{}` `{}`
Only defined if the current system is macosx.  

### `unix{}` `{}`
Only defined if the current system is unix.  

## File-system ops

### `path_separator` -> _string_  
Returns `"\\"` if current system is windows else `"/"`.  

### `connect_path_elems` _elems_ -> _string_  
`elems : string list`  
Connects the given path elements with `path_separator`.  
```
> connect_path_elems : {list "a"}
"a"
> connect_path_elems : {list "a"|"b"|"f.txt"}
"a/b/f.txt"
```

### `get_extension` _file_ -> _string_  
`file : string`  
Returns the extension of the given file string.  
```
> get_extension:"a.txt"
"txt"
> get_extension:"f/a.b.txt"
"txt"
> get_extension:"f/a"
""
```

### `get_path_elements` _path_ -> _string_ _list_  
`path : string`  
Returns the elements of the given path string.  
```
> get_path_elements : "a"
("a";)
> get_path_elements : "a/b.txt"
("a", "b.txt";)
```

### `get_path_to_file` _file_ -> _string_  
`file : string`  
Returns the path leading to _file_.  

Does not access the filesystem.  
```
> get_path_to_file:"f.txt"
""
> get_path_to_file:"a/f.txt"
"a"
> get_path_to_file:"a/b/f.txt"
"a/b"
```

### `build_path` _elems_ -> _string_  
`elems : list`  
Builds a path out of the given path elements.  

### `ls_build` _arg_ -> _string_ _list_  
`arg : string`  
Returns a list of strings like `ls` except now every element  
has been build with _arg_ preceding it.  

### `ls_rec` _arg_ -> _string_ _list_  
`arg : string`  
Recursively calls `ls_build` and returns a list of all files and directories under _arg_.  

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

### `directory?` _f_ -> _bool_  
`f : string`  
Accesses the filesystem and returns whether _f_ exists as a directory.  

### `file?` _f_ -> _bool_  
`f : string`  
Accesses the filesystem and returns whether _f_ exists as a file.  

### `expand_path` _path_ -> _string_  
`path : string`  
Expands _path_ to an absolute form.  

The given path is presumed to be relative to the current directory  
unless an absolute path is given.  
```
> expand_path:"~/d/f.txt"
"/home/myuser/d/f.txt"
> cd ""
"/home/myuser/"
> expand_path:"a.txt"
"/home/myuser/a.txt"
```  

### `randomf` () -> _float_    
Generates a random float in `(0 1)`.  

### `random` _n1_ _n2_ -> _int_  
`n1 : int, n2 : int`  
Generates a random int in `[n1 n2)`.  

If `n1 >= n2` or `(n2 - n1) < 4294967087` then raises a `CONTRACT` exception.  
  
### `sleep` _seconds_ -> _void_  
`seconds : string`  
Sleeps for the given number of seconds.  