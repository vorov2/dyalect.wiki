* [Basic syntax](#basic_syntax)
* [Returning from functions](#returning_from_functions)
* [Functions as first class values](#functions_as_first_class_values)
* [Lambdas](#lambdas)
* [Closures](#closures)
* [Variadic](#variadic_functions)
* [Iterators](#iterators)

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
<a name="returning_from_functions"></a>
## Returning from functions

Empty body is also allowed (but is pretty pointless).

A `return` keyword is supported but not required:

```swift
func sum(x, y) {
    return x + y
}
```

This is a complete equivalent of the previous example. However, you might need to use `return` in some cases, e.g.:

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

In this example we use `return` to escape from a function without executing the rest of the code. If we run this function from Dya, it would produce the following:

```
dy>div(12, 0)
Division by zero! Big mistake!
0 :: Integer
```

The following would still compile - but with a different effect:

```swift
func div(x, y) {
    if y == 0 {
        print("Division by zero? Big mistake!")
        0
    }
    x / y
}
```

And if we try to run it...

```
dy>div(12, 0)
Division by zero! Big mistake!
Runtime exception Dy607: Division by zero.
...
```

In the latter function we have triggered a dangerous situation but haven't exited our function. We simply pushed a value `0` which was completely ignored and continued the execution.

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

<a name="variadic_functions"></a>
## Variadic functions

Last but not least - functions in Dy can accepts unlimited number of arguments. Such functions are called _variadic_. In order to declare a variadic function you should append three dots to the name of the last argument:

```swift
func format(str, args...) {
    //do some string formatting
}

//All these calls are valid:
format("X and Y haven't come")
format("X = {0}", 12)
format("X = {0} and Y = {1}", 12, 14)
```

The last argument in variadic functions is in fact a tuple, and a function can access its parameters using regular operators available for tuple, e.g. indexing, etc.:

```swift
var x = if #args > 0 { args[0] }
var y = if #args > 1 { args[1] }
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