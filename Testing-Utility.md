# std_lib::testing.cm

### `#:import` "std_lib::testing.cm"  
import the testing utility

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