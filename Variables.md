* [Variables and constants](#variables_and_constants)
* [Lexical scoping](#lexical_scoping)
* [Variables and automatic release of resources](#autos)
* [Lazy variables](#lazy)

<a name="variables_and_constants"></a> 
# Variables and constants

Variables in Dy are declared using `var` keyword. Constants - with `let` keyword.

Simple and straight:

```swift
var x = 2 //You might change that
var y //You can initialize this one later
let pi = 3.14 //This one cannot be changed
```

You can test it in Dya (Dyalect interactive console):

```
dy>y = 12
12 :: Integer

dy>pi = 4.6
<stdio>(1,1): Error Dy205: Unable to change a value of constant "pi"
```

In other words, `let` declares a name that cannot be associated with any other value. However, the value itself can be changed (if this value supports mutation). For example:

```
dy>let arr = [1,2,3]

dy>arr[0] = 111

dy>arr
[111, 2, 3] :: Array
```

This behavior is similar to `readonly` fields in C#.

Variables in Dy (and that include function names) *should always start from a lowercase letter*. Dy assumes that if an identifier starts with an uppercase character, it refers to a type, constructor or method name. For example:

```swift
let Foo = 42
```

Unless you have a declared type `Foo`, this code won't even compile. It is interpreted by Dyalect in the following way: take a value `42` and test if this value is of type `Foo`.

<a name="lexical_scoping"></a>
# Lexical scoping

Variables in Dyalect use lexical scoping. To put it simple - each block with curly brackets opens a new lexical scope, a new "set" of names. You can access variables declared in parent scopes, but you can also shadow these variables:

```swift
let x = 12
let y = 24

print(y) //Prints: 24

{
    //Print a variable from parent scope
    print(x)

    //This is a new variable
    let y = 240    
    print(y) //Prints: 240
}
``` 

If a variable is declared in a parent function (or in a global scope), you can access it using `base` keyword:

```swift
let x = 42 //global variable

func foo() {
    let x = 0.2 //local variable
    base.x //evaluates to 42
}
```

<a name="autos"></a>
# Variables and automatic release of resources

A variable can be initialized with an object that needs to be disposed sometime later in the program (e.g. to close file system handles, terminate connections, etc.). The direct approach to this is not reliable and error prone:

```swift
func readFromFile(fileName) {
    let file = openFile(fileName)
    let txt = readAllText(file)
    //sometime later
    file.Dispose() //A method call
    return txt
}
```

What if an exception occurs before you call `Dispose` method? What if you simply forget to close it?

Dyalect offers a simple and convenient way to resolve these problems. A variable (like the one above) can be declared with the special `auto` keyword:

```swift
func readFromFile(fileName) {
    auto file = openFile(fileName)
    let txt = readAllText(file)
    //sometime later
    return txt
} //a file is automatically closed right before the function returns
```

Now run-time environment would automatically call `Dispose` method for your object each time it encounters an end of the scope. You can even create your lexical scope with pair of curly brackets and Dyalect would `Dispose` the file at the closing bracket:

```swift
func readFromFile(fileName) {
    {
         auto file = openFile(fileName)
         let txt = readAllText(file)
    } //a file is automatically closed right here
    //sometime later
    return txt
} 
```

This approach works with `return`, `yield`, `break` and `continue`. If an object is initialized through an `auto` statement, its `Dispose` method would be called no matter what - even if an exception is generated right after the declaration.

All variables declared using `auto` are constants - you cannot modify their value at run-time.

<a name="lazy"></a>
# Lazy variables

Dyalect has a concept of _lazy variables_. Lazy variables (or to be more precise - lazy constants) are variables with deferred execution
of the initialization block. A regular variable binding is executed immediately. The following code:

```swift
let x = {
    print("Hello, world!")
}
```

outputs `"Hello, world!"`. Lazy variable work differently. The code like so:

```swift
lazy x = {
    print("Hello, world!")
}
```

would run silently, with no console output, because code on the right hand of the `x` assignment is not yet executed. It will get executed when you reference it first time:

```swift
//Assignment to another variable is also a reference
let y = x //Outputs: "Hello, world!"
```

Let's take another example:

```swift
lazy x = {
    print("Lazy is executed")
    2 + 2
}

print(x + x)
print(x + 2)
print(x * 2)
```

This code would output the following to the console:

```
Lazy is executed
8
6
8
```

As you have noticed `"Lazy is executed"` is printed only once - lazy initialization blocks are always executed just once. This is usually done by explicit reference of the lazy variable and might not happen at all. However, if your lazy variable is global and is included in the module export, it will always get evaluated before module terminates.