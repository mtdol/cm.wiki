# std.cm -> System

## Macros

### `windows{}` `{}`
Only defined if the current system is windows.  

### `macosx{}` `{}`
Only defined if the current system is macosx.  

### `unix{}` `{}`
Only defined if the current system is unix.  

## General

### `exit` _id_ -> (exits)  
`id : any`  
Exits cm.  
_id_ is used as the exit code as long as `id : int` and `0 <= i <= 255`.  
Otherwise `1` is used as the exit code.  

### `eval` _query_ -> _list_  
`query : string`  
Evaluates the statements contained in the string _query_ and returns a list representing
the results of each statement.
```
> eval : "1 + 2."
(3;)
> eval : "1 + 2. \"abc\" $ \"d\"."
(3, "abcd";)
```  

### `evalxp` _query_ -> _any_  
`str : string`  
Evaluates the expresson contained in the string _query_ and returns the result.
```
> evalxp : "1 + 2"
3
```  

### `system_type` -> _string_   
The type of the system, either `"windows"`, `"macosx"`, or `"unix"`.  

### `system` _request_ -> _bool_   
`request : string`  
Runs the _request_ using `cmd` if on windows or `bash` if on linux.  
Returns `true` if the request ran successfully, else `false`.  

### `sysres` _request_ -> _string_   
`request : string`  
Runs the _request_ using `cmd` if on windows or `bash` if on linux.  
Returns the result of the request.  

### `ls` _f_ -> _string_ _list_    
`f : string`  
Returns the contents of the active directory as a string list.  

### `cd` _dir_ -> _string_ | _void_    
`dir : string`  
Returns the active directory if _dir_ is "", else sets the active directory to _dir_.  
Does not access the file-system.  

### `cp` _f1_ _f2_ -> _void_    
`f1 : string, f2 : string`  
Copies _f1_ to _f2_.  

### `mv` _f1_ _f2_ -> _void_  
`f1 : string, f2 : string`  
Moves _f1_ to _f2_.  

### `rm` _f_ -> _void_    
`f : string`  
Removes _f_.  

### `mkdir` _dir_ -> _void_    
`dir : string`  
Creates the directory _dir_.  

### `getlinesf` _file_ -> _string_ _list_  
`file : string`  
Returns the lines in _file_ as a list of strings.

### `writestrf` _v_ _file_ -> _void_  
`v : string, file : string`  
Writes _v_ to _file_, clearing out the file if it already exists.

### `appendstrf` _v_ _file_ -> _void_  
`v : string, file : string`  
Writes _v_ to _file_, appending to the file if it already exists.  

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

### `cd_check` _dir_ -> _void_  
`dir : string`  
`cd`s to the given directory _dir_ if it exists, else raises a `SYSTEM` exception.  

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