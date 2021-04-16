# Regex
The language's regex engine directly calls the racket regex engine.  
As a result, the regex forms are the same as the `#px` regexp forms in racket:  

[_racket regexp_](https://docs.racket-lang.org/reference/regexp.html)

## Forms

### `regex` _args_ -> _bool_ | _string_ _list_ 
`args : list`  

_args_ :  
`{list "regexp-match" | pattern | str}` ->  
Returns `false` if the pattern could not be matched  
else a list of match results.  

`{list "regexp-match*" | pattern | str}` ->  
Returns a list similar to the `regexp-match*` with the `#:match-select values` switch  
in racket, else returns `false`.  

`{list "regexp-match?" | pattern | str}` ->  
Returns `true` if the pattern is matched, else `false`.  

`{list "regexp-split" | pattern | str}` ->  
Splits the _str_ by the _pattern_ and returns a list of matches.  

`{list "regexp-replace" | pattern | str | insert}` ->  
Replaces the first instance of _pattern_ in _str_ with _insert_.  

`{list "regexp-replace*" | pattern | str}` ->  
Replaces all instances of _pattern_ in _str_ with _insert_.  