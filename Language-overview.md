* [Basic principles](#basic_principles)
* [Variables](#vars)
* [Control flow](#flow)
* [Everything is an expression](#everything_is_an_expression)
* [Data types](#datatypes)
* [Functions](#functions)
* [Methods](#methods)
* [Custom types](#custom-types)


<a name="basic_principles"></a>
# Basic principles

Dy has a C style syntax, heavily inspired by such languages as Swift, Go and C#. Semicolons in Dy are optional, however you might need them if you want to place several statements on one line. For example, the following code doesn't need semicolons:

```swift
yield 1
yield 2
```

However this one does:

```swift
yield 1; yield 2
```

Like C Dy uses parens for grouping, e.g.:

```swift
var x = 12 + 6 / 3 //x equals 14
var y = (12 + 6) / 3 //x equals 6
```
Dy is not an identation sensitive language (like Python, for example). Instead Dy uses C style curly brackets for blocks of code:

```swift
if x > 0 {
    return x    
}
```

Actually, all the control structures in Dy *require* curly brackets while parens are completely optional. For example, this C# code is invalid in Dy and won't even compile:

```swift
if (x > 0)
    return x;
```

The same stays true for loops.

Dy:

```swift
while true {
    //My endless job
}
```

C#:

```c#
while (true)
    doSomething();
```

Dy is a freeform language, which means that in most cases it would ignore line breaks as well. Sometimes however it might take them into account. Rules here are very intuitive, simple (and similar to Swift).

For example, the following code:

```swift
x = foo
(1, 2, 3)
```

means: write to `x` a value of `foo` and return a tuple `(1,2,3)`. Yes, Dy has tuples. And yes, `return` keyword is still here with us, but is optional (unless you want to break from a function early on).

Now the second code sample:

```swift
x = foo (1, 2, 3)
```

This one has a completely different meaning. It reads: call a function `foo` with three arguments (`1`, `2` and `3` respectively) and write the result to the variable `x`.

In this particular case Dy would take into account a line break while trying to decide whether we have a function call here or a tuple.

A similar thing with array and indexers. Return an array of one element:

```swift
x = foo
[1]
```

Get an element from an array with an index `1`:

```swift
x = foo[1]
```

Ok, let's move forward.

<a name="vars"></a>
# Variables

As you can see from the code above you cand declare a new variable using a `var` keyword like so:

```swift
var one = 1
var two = 2
```

The code above creates two variables in the proper meaning of this word - you can change their values any time you like:

```swift
one = 2
two = 1
```

However in a lot of cases such an operation doesn't really make sense. Why would you want your `one` variable return `2` when `two` returns `1`? Because of that Dy introduces a concept of read-only variables:

```swift
let one = 1
let two = 2
```

Now if you try to change a value of any of these you will get a compilation error. It makes sense to use `let` in most of the cases when you don't need or plan to change a value of variables. In other words it is a good idea to consider using `let` *by default*.

It is important to remember that unlike many other languages variables in Dyalect (including function and method names) *should always start with a lowercase letter*, e.g. `let foo = 42` is a totally valid code, but `let Foo = 42` wouldn't even compile.

For a more in-depth discussion of variables you can refer to the [article](Variables) of the same name.

<a name="flow"></a>
# Control flow

Dyalect doesn't invent a wheel and uses control flow constructs which are pretty similar to other programming languages. The most basic of all is of course a conditional `if`-`else` operator which you have already seen in the code samples above:

```swift
let x = 2

if x > 0 {
    print("x is >0")
} else {
    print("x is <0")
}
```

`else` clause is optional and can be omitted if you wish so.

Dy supports cycles in the form of `while`, `do`-`while` and `for`. `while` is the most basic of them - it executes until its condition holds `true`:

```swift
var x = 10
while x > 0 {
     print(x)
     x -= 1
}
```

A `while true { }` loop would execute forever unless you decide to `break` its execution. `do`-`while` is pretty similar to this one with the only exception that it would execute at least once even if condition inside `while` doesn't evaluate to `true`.

`for` can come in handy if you want to iterate through the elements of a collection:

```swift
for x in [1,2,3,4,5] {
    print(x)
}
```

Of course all these constructs have [much more](Control-flow) capabilities than shown here, but you should get the basic idea.

<a name="everything_is_an_expression"></a>
# Everything is an expression

Dy is an expression centric language, which means that almost everything in Dy is an expression. (By the way expression is something that always yields a value).

Consider the following code sample:

```swift
var x
if y < 0 {
    x = -y
} else {
    x = y
}
```

This code is correct, however Dy allows you to write it in a different manner:

```swift
let x = 
    if y < 0 {
        -y
    } else {
        y
    }
```

Actually even the block inside curly brackets can be used as an expression by itself!

```swift
let z = {
    var x = 2
    var y = 4
    x + y
}
```

Loops are expressions as well (and can even yield values):

```swift
let xs = [1, 3, 5, 8]
let y = 
    for x in xs {
        if x % 2 == 0 {
            break x
        }
    }
y
```

The code above evaluates to `8`.

<a name="datatypes"></a>
# Data types

Dyalect comes with a broad set of built-in data types: 
* a [nil](Nil) data type which is somewhat similar to `null` in other languages but is a regular value with a set of supported operations;
* numeric types (such as [integers](Integer) and [floats](Float));
* [boolean](Bool) type, that can be used to represent `true` and `false` values;
* [string](String) type for representation of an arbitrary text through a collection of [characters](Char);
* various collections, including fixed length [tuples](Tuple), dynamic [arrays](Array), [dictionaries](Dictionary) for representing a collection of key and value pairs based on hashing algorithm, [sets](Set) for collections of unique values and [iterators](Iterator) which can be seen as an abstraction for all other collections (including string);
* [modules](Modules) that can help you to split programs in separate unit and are also first class values;
* [errors](Error) for representing built-in errors and constructing custom errors;
* [types](TypeInfo) for representing type information which can be manupulated as a regular value;
* and, of course, [functions](Functions).

You can read about all these data types in separate articles.

<a name="functions"></a>
# Functions

Dy like many other languages supports a concept of *first-class functions*. These are functions that can be treated like regular values. You can store them in variables, pass as arguments to other functions and so on. For example:

```swift
func filter(seq, predicate) {
    for x in seq when predicate(x) {
        yield x
    }
}

filter([1..10], x => x % 2 == 0)
```

An anonymous function can be created using a C# syntax:

```swift
(x, y) => x + y
```

However, while in C# such functions are fundamentally different from regular named functions, the only difference between them in Dy is the lack of a name for anonymous functions (and this name can be added by assigning a function to a variable):

```swift
let sum1 = (x, y) => x + y
func sum2(x, y) {
    x + y
}
```

You can reference both functions from this example by their name and use exactly in the same manner. Anonymous functions can even include a body with multiple statements:

```swift
let div = (x, y) => {
    if y < 0 {
        return (false, 0)
    }
    return (true, x / y)
}
```

Functions in Dyalect can have optional parameters. You can make any function parameter optional by assigning a default value to it:

```swift
func hello(username = "Anonymous") {
   print("Hello, " + username + "!")
}

hello("John Doe") //Prints "Hello, John Doe!"
hello() //Prints "Hello, Anonymous!"
```

Default values for function parameters must be of a primitive type (integers, floats, characters, strings or nil). A function can have any number of optional parameters (or none if you don't need that).

Another interesting feature of Dyalect function is *named parameters*. You have probably noticed that all function parameters have distinct and unique names. Why not use them in function call? And Dyalect allows that - as a result you can pass arguments to a function using their names as well as their positions in a parameter list:

```swift
func sum(x, y, z) {
    x + y + z
}

sum(1, 2, 3) //All arguments are passed based on their positions
sum(x: 1, y: 2, z: 3) //All arguments are passed by name
sum(1, z: 3, y: 2) //Mixed approach
```

When you pass arguments by name that can be provided in any order you like, e.g. you can call function `sum(x, y, z)` as `sum(z:, y: x:)`. You can also mix positional and named arguments. However there is one important limitation - positional arguments should always preceed named arguments. In other words, it is error to invoke a function like so:

```swift
sum(x: 1, 2, 3)
```

Functions have a lot of other cool features, you can read about them in an article about [functions](Functions).

<a href="methods"></a>
# Methods

A _method_ is a function that is a member of some data type. For example, an `Integer` data type has a member function (or a _method_) `IsMultiple`:

```swift
let x = 42
x.IsMultiple(2)
```

You can add a new method to an existing type such as integer like so:

```swift
func Integer.DoubleMe() {
    this + this
}
```

An instance of a type is always accessible inside method through a special `this` variable, as you can see from an example above.

Dyalect also has a notion of _static methods_ - these are methods that can be invoked against a type itself, and not an instance. For example:

```swift
Integer.Max() //Returns maximum value for an integer
```

This is how you can write your own static methods:

```swift
func static Integer.IsPositive(n) {
    return n > 0
}
```

<a href="custom-types"></a>
# Custom types

Dyalect allows you to create [your own data types](Custom-types). In the simplest form a custom data type looks like so:

```swift
type Foo(x)
```

This type has a single constructor `Foo` (of the same name as type itself) which accepts a single argument of any type. You can add your methods to this type in the same way as for built-in types:

```swift
func Foo.GetValue() {
    return this.x
}

let f = Foo(42)
print(f.GetValue()) //Prints: 42
```

Of course you can create types with multiple constructors like so:

```swift
type Option = Some(x) or None()
```

You can check which constructors was used to create a type through [pattern matching](Pattern-matching) like so:

```swift
//You can to specify a name of the type if
//a constructor has a different name
let v = Option.Some(42)

match v {
    Some(x) => print(x),
    None() = > print("We've got nothing.")
}
```