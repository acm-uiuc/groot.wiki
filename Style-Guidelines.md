__Go__ (just use a linter basically):
```go
//Function Signatures:
func foo(arg1: int, arg2: bool) { 

//if/else 
if x == y {
  return x
}
return y 

//No non bracketed blocks
//wrong:
if x == 1
  return true 
//correct:
if x == 1 {
  return true
}
```

__JS__ (Use something like ESLint) 
```js
//Function Signatures:
function foo(arg1: int, arg2: bool) { 

//if/else 
if x == y {
  return x
}
return y 

//No non bracketed blocks
//wrong:
if x == 1
  return true 
//correct:
if x == 1 {
  return true
}
```
__Ruby__: 
  good indenting basically 

__Python__:
  Follow [pep8](https://www.python.org/dev/peps/pep-0008/)
