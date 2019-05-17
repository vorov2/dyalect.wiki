* [Basic syntax](#basic_syntax)
* [Returning from functions](#returning_from_functions)
* [Functions as first class values](#functions_as_first_class_values)
* [Lambdas](#lambdas)
* [Closures](#closures)
* [Nested functions](#nested_functions)
* [Variadic](#variadic_functions)
* [Named arguments](#named_arguments)
* [Optional parameters](#optional_parameters)
* [Iterators](#iterators)
* [Traits](#traits)

<a name="basic_syntax"></a>
## Basic syntax

You can declare a function using the following syntax (very similar to Swift):

```swift
func sum(x, y) {
    x + y
}
```

Functions always start with a `func` keyword, followed by a function name and a list of arguments. A function body is enclosed in curly brackets. 

if a function doesn't accept arguments - just leave empty parens:

```swift
func action() {

}
```

Empty body is also allowed (but is pretty pointless).

<a name="returning_from_functions"></a>
## Returning from functions

A `return` keyword is supported but not required:

```swift
func sum(x, y) {
    return x + y
}
```

This is a complete equivalent to the following code:

```swift
func sum(x, y) {
    x + y
}
```

However, you might need to use `return` in some cases, e.g.:

```swift
func div(x, y) {
    if y == 0 {
        //Division by zero? No way!
        print("Division by zero? Big mistake!")
        return 0
    }
    x / y
}
```

In this example we use `return` to escape from a function without executing the rest of the code. 

<a name="functions_as_first_class_values"></a>
## Functions as first class values

Functions in Dy are first class which means that you can treat them like any other values, e.g. assign to variables, pass to other functions and so on:

```swift
func findBy(xs, predicate) {
    for x in xs {
        if predicate(x) {
            return (true, x)
        }
    }
    (false, nil)
}

func isEven(x) {
    x % 2 == 0
}

var result = findBy([1,2,3,4,5,6], isEven)
```

<a name="lambdas"></a>
## Lambdas

Dyalect also supports anonymous functions (so called lambdas or functions as expressions) with syntax similar to the one used in C# language. We can update the code sample above using the lambda syntax:

```swift
func findBy(xs, predicate) {
    //implementation
}

var result = findBy([1,2,3,4,5,6], x => x % 2 == 0)
```

Lambda can accept multiple arguments:

```swift
func fold(xs, fn) {
    var accum = 0
    for x in xs {
        accum = fn(accum, x)
    }
    accum
}
fold([1,2,3,4,5,6], (acc,x) => acc + x)
```

The example above sums all elements in array.

If a lambda doesn't accept any arguments just leave the empty parens (like with regular functions).

<a name="closures"></a>
## Closures

All functions in Dy are closures - it means that they capture variables declared in the parent scope:

```swift
{    
    var x = 12 //Not a global variable

    func someMath(y) {
        x + y //Variable x is captured
    }
}
```

<a name="nested_functions"></a>
## Nested functions

Functions in Dy can be nested - it mean that you can declare a function inside another function:

```swift
func grandParent() {
    func parent() {
        func child() {
            "Hey, I'm from child!"
        }
        child()
    }
    parent()
}
```

Local functions share the same properties with regular functions - you can pass them as arguments, etc. Of course these functions are encapsulted - you are not able to access them outside of parent functions.

Each function has its own lexical scope:

```swift
func parent(x) {
    func child() {
        var x = "another x"
        x    
    }
    x + " and " + child()
}
var res = parent("x") 
print(res) //prints "x and another x"
```

Sometimes you might need to access a variable from a base function (or from a global scope). You can use a `base` keyword for that:

```swift
func parent(x) {
    func child() {
        var x = "another x"
        base.x    
    }
    x + " and " + child()
}
var res = parent("x") 
print(res) //prints "x and x"
```

<a name="variadic_functions"></a>
## Variadic functions

Last but not least - functions in Dy can accepts unlimited number of arguments. Such functions are called _variadic_. In order to declare a variadic function you should append three dots to the name of one of its parameters:

```swift
func format(str, args...) {
    //do some string formatting
}

//All these calls are valid:
format("X and Y haven't come")
format("X = {0}", 12)
format("X = {0} and Y = {1}", 12, 14)
```

A parameter with tree dots becomes a tuple:

```swift
var x = if args.len() > 0 { args[0] }
var y = if args.len() > 1 { args[1] }
```

<a name="named_arguments"></a>
## Named arguments

A typical way to pass arguments to a function is to place them in a right position, e.g.:

```swift
func triple(x, y, z) {
    (x, y, z)
}
triple(1,2,3) //evaluates to (x: 1, y: 2, z: 3)
```

Dy also supports passing arguments by their names (in this case an order of arguments is not important):

```swift
triple(z: 3, y: 2, x: 1) //evaluates to (x: 1, y: 2, z: 3)
```

It is possible to mix named and positional arguments:

```swift
triple(y: 2, x: 1, 3) //evaluates to (x: 1, y: 2, z: 3)
```

<a name="optional_parameters"></a>
## Optional parameters

Dy also support optional parameters with default values - if a value is not passed than a default value is used:

```swift
func makeArray(size, element = 0) {
  var arr = []
  for x in 1..size {
      arr.add(element)
  }
  return arr
}
```

A function above creates an empty array filled with some values. By default it creates an array filled with zeros, e.g. a
`makeArray(3)` would result in an array `[0, 0, 0]`, but `makeArray(3, 42)` would return `[42, 42, 42]`.

Default parameter values must of a primitive type - only values of types `Integer`, `Float`, `Char`, `String`, `Bool` and `Nil` are supported.

It is also possible to use parameters with default values in variadic functions. Even functions like this are supported:

```swift
func print(values..., separator = ",", terminator = "\n") {
}
```

In this case, when optional parameters are placed after three dots, they would only accept values if these values are passed by name:

```swift
print(1, 2, 3) //separator and terminator have their default values
print(1, 2, 3, terminator: ".") //terminator is ".", separator - default
```

<a name="iterators"></a>
## Iterators

Iterators in Dy is a separate data type that is based on functions and can be used to represent any contains (collections, etc.) in a common way:

```swift
func numbers(x, y, z) {
    yield x
    yield y
    yield z
}
```

Iterators are somewhat close to `IEnumerable` interface in C#, but are functions, not interfaces. For more detail please refer to the [Iterators](#iterators) article.

<a name="traits"></a>
## Traits

Traits are functions that extend the behavior of types. In fact traits in Dy are very similar to methods in such languages as C#. The only difference that unlike methods traits can be declared "outside" of their type - even in a different module. As a result you can write traits even for primitive types:

```swift
func Integer.double() {
    this + this
}

12.double() //would output 24
```

Have you noticed `this` keyword? It is also pretty similar to the C# style languages. `this` returns a reference to the instance of a type which is being extended by our function.

You can find more information about traits in the [Traits](traits) article.