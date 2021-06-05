# std_lib::testing.cm

## Import

### `#:import` "std_lib::testing.cm"  
import the testing utility

## Running test files
Use  
```cm.rkt --test "file/directory" "file/directory" ...```   
to run the testing utility on a set of given testing files.  

Testing files should ideally end in `.test.cm` to differentiate them  
from testable source code.   

## Functions

### `main` _args_ -> _void_  
`args : string list`  
Takes every `string` in _args_ and treats it as either a file or directory.  
Recursively loads all `.cm` files in each file or directory, printing testing info as they are run.  

### _static_ `print_failures?` `:=` _bool_  
Determines whether debug info will be printed upon a test failure.  

### `assert_equal` _elem1_ _elem2_ -> _bool_  
`elem1 : any, elem2 : any`  
Asserts that `elem1 == elem2`.  
Returns `true` and logs success if true else returns `false` and logs a test failure.  

### `assert_not_equal` _elem1_ _elem2_ -> _bool_  
`elem1 : any, elem2 : any`  
Asserts that `elem1 !== elem2`.  
Returns `true` and logs success if true else returns `false` and logs a test failure.  

### `assert_equalf` _f_ _elem1_ _elem2_ -> _bool_  
`f : (any -> any -> bool), elem1 : any, elem2 : any`  
Asserts that `f : elem1 : elem2`.  
Returns `true` and logs success if true else returns `false` and logs a test failure.  

### `assert_failure` _f_ _args_ -> _bool_  
`f : fun, args : list`  
Asserts that `appl f args` raises an exception.  
Returns `true` and logs success if true else returns `false` and logs a test failure.  

### `assert_failure_id` _id_ _f_ _args_ -> _bool_  
`id : string, f : fun, args : list`  
Asserts that `appl f args` raises an exception with type _id_.  
Returns `true` and logs success if true else returns `false` and logs a test failure.  
```
> assert_failure_id : "CONTRACT" : add1 : "a"
true
```