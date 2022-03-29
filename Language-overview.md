* [Basic principles](#basic_principles)
* [Variables](#vars)
* [Control flow](#flow)
* [Everything is an expression](#everything_is_an_expression)
* [Data types](#datatypes)
* [Functions](#functions)
* [Methods](#methods)
* [Custom types](#custom-types)
* [Indexers and properties](#indexers)
* [Modules](#modules)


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

You can read about all these data types in separate articles. But I will give a short overview of the most basic types here:

Nil has a single value of `nil` - use when there is nothing else you can use. All variables are initialized by `nil` if don't explicitly initialize them. All functions return `nil` if they don't explicitly return anything.

Boolean has two values - `true` and `false`. All values in Dyalect can be converted to booleans. Everything except `nil` and `false` becomes `true`, but those two are converted to `false`.

Strings are written in `"double quotes"` and chars in single quotes like so: `'c'`. String is an immutable sequence of characters. If you sum several chars like so: `'a' + 'b' + 'c'` they would turn into a string. Indexer of a string returns a character: `"string"[0]` returns `'s'`.

Arrays and tuples are two most commonly used collection types. Arrays are created like so: `[1, 2, 3]` and tuples like so: `(1, 2, 3)`. You can add and remove elements to arrays using `Add`, `Remove` and `Insert` methods. You can't modify tuples in-place - they are of fixed length and immutable by default. Tuples however allows you attach labels to elements and access these elements using labels:

```swift
let pt = (x: 1, y: 2) //Also a tuple
print(pt.x) //Prints: 1
print(pt.y) //Prints: 2
```

Iterator is an abstraction that allows you to treat all collections in the same way. All collections can be converted to iterator using a `Iterate` method. In fact `for` cycle does it for your automatically:

```swift
//Iterate array
for x in [1, 2, 3] { }

//Iterate tuple
for x in (1, 2, 3) { }
```

All types in Dyalect support `GetType` method which obtains type information. Type information if itself a separate type `TypeInfo`. You can reference it directly by a type name or using `GetType` method:

```swift
42.GetType() == Integer //Evaluates to true
```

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

<a href="indexers"></a>
# Indexers and properties

Properties are special functions that are invoked like field references. A single property is a pair of two function - a getter (declared using `get` keyword) and a setter (declared using `set` keyword). You can declare either or both of them:

```swift
func get Integer.IsEven() {
    return this % 2 == 0
}

let x = 42
print(x.IsEven) //Invoked like a regular field
```

Another example:

```swift
func get Array.FirstElement() {
    throw @IndexOutOfRange(value) when this.Length() == 0
    return this[0]
}

func set Array.FirstElement(value) {
    throw @IndexOutOfRange(value) when this.Length() == 0
    this[0] = value
}

let xs = [1, 2, 3]
print(xs.FirstElement) //Outputs: 1
xs.FirstElement = 101
print(xs.FirstElement) //Outputs: 101
```

Indexers are a little bit different story. Indexers are normally used by collections to provide an access to their elements based on index or key. Here is an example of an indexer is Dyalect:

```swift
let xs = [1, 2, 3] //An array
print(xs[1]) //Prints second element of an array
xs[1] = 22 //Change second element of an array
```

Indexers can provide read, write and read-write access to elements. Most of Dyalect collections including strings, dictionaries, sets, arrays and tuples provide a support for indexers. However it is also possible to implement indexers by yourself!

```swift
type Foo(var x, var y, var z)

func get Foo[index] {
    match index {
        0 => ini.x,
        1 => ini.y,
        2 => ini.z,
        _ => @IndexOutOfRange(index)
    }
}

func set Foo[index, value] {
    match index {
        0 => ini.x = value,
        1 => ini.y = value,
        2 => ini.z = value,
        _ => @IndexOutOfRange(index)
    }
}
```

A keyword `ini` is a special variable similar to `this`, but unlike `this` it returns an initial value that was used to construct an instance of our type - in the example above a tuple with three elements.

Indexers are special properties which are declared using `get` or `set` keywords. A getter should have a single index argument, and a setter - a pair of index and value arguments. You can declare only a setter, a getter or both. It is possible to declare indexers for built-in and custom types.

<a name="modules"></a>
# Modules

Every file in Dyalect is a module. A module has several useful properties - it can be used to group related functionality, provides encapsulation and is used by compiler as a translation unit. It means that you can compile modules into object files separately.

Modules can declare functions, constants and types. In order to import module you should use an `import` directive like so:

```swift
import foo
```

The code above tries to import module `foo.dy` which is either located in the same directory as currently executing file or in shared directories. You can read more about module path resolution in an article about [modules](Modules).

It is also possible to specify local path for a module like so:

```swift
import lib/misc/foo
```

Let's say that currently executing file is located at `/home/code/main.dy`. Now Dyalect will try to load module `foo` from a directory `/home/code/lib/misc`.

You can refer to a loaded module through it's name - modules in Dyalect are first class values, you can pass them to functions and so on, you can also fully qualify functions and types from modules for name disambiguation. It is also possible to give aliases to modules - in such a case you would have to reference an imported module by it's alias:

```swift
import bar = lib/misc/foo

//Call function "helloWorld" from module "bar"
//The prefix "bar" is not required, but can be used 
//for namespacing and disambiguation 
bar.helloWorld()
```

As long as modules in Dyalect are first class values you can treat them as tuples - you can pattern match them as tuples or dynamically obtain a module member using indexer syntax: `bar["helloWorld"]()` is equivalent to `bar.helloWorld()` or just to `helloWorld()` (if there are not other conflicting names in the scope).