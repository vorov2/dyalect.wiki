![](https://img.shields.io/badge/completed-90%25-green.svg)

* [Variables and constants](#variables_and_constants)
* [Lexical scoping](#lexical_scoping)

<a name="variables_and_constants"></a>
## Variables and constants

Variables in Dy are declared using `var` keyword. And constants - with `const` keyword.

Simple and straight:

```swift
var x = 2 //You might change that
var y //You can initialize this one later
const pi = 3.14 //An this one cannot be changed
```

You can test it in Dya (Dyalect interactive console):

```
dy>y = 12
12 :: Integer

dy>pi = 4.6
<stdio>(1,1): Error Dy205: Unable to change a value of constant "pi"
```

In other words `const` declares a name that cannot be associated with another value. However the value itself can be changes (if this value supports mutation). For example:

```
dy>const arr = [1,2,3]

dy>arr[0] = 111

dy>arr
[111, 2, 3] :: Array
```

This behavior is similar to `readonly` fields in C#.

<a name="lexical_scoping"></a>
## Lexical scoping

Variables in Dyalect use lexical scoping. To put it simple - each block with curly brackets opens a new lexical scope, a new "set" of names. You can access variables declared in parent scopes but you can also shadow this variables:

```swift
var x = 12
var y = 24

print(y) //Prints: 24

{
    //Print a variable from parent scope
    print(x)

    //This is a new variable
    var y = 240    
    print(y) //Prints: 240
}
``` 