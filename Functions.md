* [Basic syntax](#basic_syntax)
* [Type annotations](#anno)
* [Returning from functions](#returning_from_functions)
* [Private functions](#private_functions)
* [Functions as first class values](#functions_as_first_class_values)
* [Mutual recursion](#rec)
* [Lambdas](#lambdas)
* [Closures](#closures)
* [Nested functions](#nested_functions) 
* [Variadic functions](#variadic_functions)
* [Named arguments](#named_arguments)
* [Optional parameters](#optional_parameters)
* [Methods](#methods)
* [Callable objects](#callable)
* [Operators](#operators)
* [Static methods](#static_methods)
* [Properties](#properties)
* [Indexers](#indexers)
* [Abstract functions](#abstract)
* [Function as data type](#members)
    * [Operators](#operators)
    * [Properties](#mproperties)
    * [Methods](#mmethods)
    * [Static methods](#static_methods)

<a name="basic_syntax"></a>
# Basic syntax

You can declare a function using the following syntax (very similar to Swift):

```swift
func sum(x, y) {
    x + y
}
```

Functions start with a `func` keyword, followed by a function name and a list of arguments. A function body is enclosed in curly brackets. If a function body consists of a single expression you can use an alternative syntax like so:

```swift
func sum(x, y) => x + y
```

if a function doesn't accept arguments - just leave empty parens:

```swift
func action() { }
```

Empty body is also allowed (but is pretty pointless).

<a name="anno"></a>
# Type Annotations

Dyalect allows to provide optional type annotations for function arguments, e.g.:

```swift
func sum(Integer x, Integer y) {
    x + y
}

sum(1, 2) //Everything works
sum(1, 12.2) //Fails, invalid type
```

Unlike statically type languages type annotation is not enforced by a compiler but dynamically checked during program execution. The code above would successfully compile but fail on a second invocation of function `sum`.

You can use any types to annotate function parameters, including [custom types](Custom-types). If a type is defined in an external module you can prefix it with a module name like so:

```swift
func sum(numeric.ComplexNumber x, numeric.ComplexNumber y) {
    //your code here
}
```

Prefixes are not required but can be useful if you want to avoid name clashes.

It is possible to specify several type names in a type annotation like so:

```swift
func sum(Integer|Float x, Integer|Float y) {
    //your code here
}
```

You can use any number of types for a single annotation:

```swift
func doubleMe(Integer|Natural|Float|Decimal x) {
    //your code here
}
```

<a name="returning_from_functions"></a>
# Returning from functions

A `return` keyword is supported but not required:

```swift
func sum(x, y) {
    return x + y
}
```

The code above is a complete equivalent to the following:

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

<a name="private_functions"></a>
# Private functions

Global functions are by default included in the module export list - it means that you can reference and invoke such a function from a different module, e.g.:

```swift
//Module "foo"
func id(x) {
    x
}

//Module "bar"
import foo
foo.id(42) //Evaluates to 42
```

However it is not always a desired behavior. If you don't want to expose your global function to the other modules you can use a `private` block like so:

```swift
private {
    func id(x) {
        x
    }
}
```

`private` blocks can contain multiple functions and/or variables.

<a name="functions_as_first_class_values"></a>
# Functions as first class values

Functions in Dy are first class values which means that you can assign them to variables, pass to other functions and so on:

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

<a name="rec"></a>
# Mutual recursion

We have learned that functions in Dyalect are regular values and as a result they always act as such. It means that you can't reference a function before it is declared, e.g. the following code would produce a compilation error:

```swift
foo()

func foo() {
    "Hello from foo!"
}
```

In other words a function declaration using a `func` keyword is essentially the same as variable declation. This behavior however might be pretty limiting. For example, the following code won't even compile:

```swift
func f(x) {
    g(x - 1) when x > 0 else x
}

func g(x) {
    f(x - 1) when x > 0 else x
}
```

Here an `f` function references `g` function, while `g` function references `f` in its turn. This situation won't be a problem in such languages as C# when you stick with methods instead of functions (and methods are treated differently and are not first class values). Dyalect in fact can offer a similar solution - let's transform our functions to methods:

```swift
type FG

static func FG.F(x) {
    FG.G(x - 1) when x > 0 else x
}

static func FG.G(x) {
    FG.F(x - 1) when x > 0 else x
}
```

It would work however you had to introduce a new type `FG` without a need. There is another, a more elegant solution to a problem - you can declare these functions as _mutually recursive_ using `and` keyword:

```swift
func f(x) {
    g(x - 1) when x > 0 else x
}
and g(x) {
    f(x - 1) when x > 0 else x
}
```

You can notice that a declaration of a `g` function starts directly with `and` keyword - it makes both functions mutually recursive. You can declare any number of functions as mutually recursive by chaining them using `and` keyword.

Remember however that methods can't be declared as mutually recursive (and in fact there is no need for that).

<a name="lambdas"></a>
# Lambdas

Dyalect also supports anonymous functions (so called lambdas) with syntax similar to the one used in C# language. We can rewrite one of the previous code samples using lambda syntax:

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

The example above sums all elements in an array. 

You can think of lambda syntax in the following way: there is a `=>` operator that is applied to an argument list and a function body. If a lambda doesn't accept any arguments just leave the empty parens (like with regular function):

```swift
let fn = () => 2 + 2
print(fn()) //prints: 4
```

There is also an alternative syntax for parameterless lambdas:

```swift
let fn = \2 + 2
```

If a nullary lambda consists of a simple expression a compiler would try to infer its arguments like so:

```swift
let xs = yields { 1, 2, 3, 4, 5, 6 }
xs.Filter(\x % 2 == 0) //Evaluates to {2, 4, 6}

//The code above is equivalent to:
xs.Filter(x => x % 2 == 0)
```

In such a case compiler would treat all name references in a lambda as parameters - as a result a lambda wouldn't be able to act as a [closure](#closures).

It is recommended to use the implicit parameters feature only for one or two parameters.

Another example:

```swift
let xs = yields { 1, 2, 3, 4, 5, 6 }

xs.Reduce(\x + y) //Evaluates to 21

//The code above is equivalent to:
xs.Reduce((x, y) => x + y)
```

<a name="closures"></a>
# Closures

Functions in Dy are closures - it means that they capture variables declared in the parent scope:

```swift
{    
    var x = 12 //Not a global variable

    func someMath(y) {
        x + y //Variable x is captured
    }
}
```

Closures unlocks powerful programming techniques and tricks. For example, you can partially apply functions using closures. Partial application allows us to create new functions from existing functions by fixing some of the arguments. Let's say that we have a `sum` function defined like so:

```swift
func sum(x, y) {
    x + y
}
```

But what if we want to create a new function that accepts just a single argument and adds a constant number to it? One solution is to implement it like so:

```swift
//This function adds a number 2 to its argument
func sum2(y) {
    sum(2, y) 
}
```

Another way is to create a `sum2` function on the fly using the following technique:

```swift
func apply(fun, x) {
    y => fun(x, y)
}

var sum2 = apply(sum, 2)
```

A function `apply` defined in the code sample above takes a function and its first argument and returns a new function in response. Thanks to the fact that Dyalect functions are closures, the returned function captures `x` from its parent. Now you can call it like so:

```swift
sum2(4) //Evaluates to 6
```

In fact you don't have to implement `apply` manually - there is already the [standard method](#apply) that can do the job.

<a name="nested_functions"></a>
# Nested functions

Functions in Dy can be nested - it mean that you can declare a function inside another function:

```swift
func grandParent() {
    func parent() {
        func child() {
            "Hello from from child!"
        }
        child()
    }
    parent()
}
```

Local functions have all the same rights as regular functions - you can pass them as arguments, etc. Of course these functions are encapsulated - you are not able to access them outside of parent functions.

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
# Variadic functions

Functions in Dy can accepts unlimited number of arguments. Such functions are called _variadic_. In order to declare a variadic function you should append three dots to the name of one of its parameters:

```swift
func format(str, args...) {
    //do some string formatting
}

//All these calls are now valid:
format("X and Y haven't come")
format("X = {0}", 12)
format("X = {0} and Y = {1}", 12, 14)
```

You can access arguments of variadic functions in the following manner:

```swift
var x = if args.len() > 0 { args[0] }
var y = if args.len() > 1 { args[1] }
```

Remember - only one parameter with three dots is allowed.

It is also possible to pass a single tuple (or array) instead of a comma separated list of arguments, however in order to do so you should reference a parameter by its name, e.g.:

```swift
func takeArgs(args...) { 
    return args.len()
}

takeArgs(1, 2, 3) //A typical call, returns 3
takeArgs(args: [1,2,3]) //Also works, returns 3 as well
takeArgs([1,2,3]) //Returns 1, an array is treated as a single argument
```

If a function has a single variadic parameter you can use labels in it's argument and it would result in a tuple with named elements:

```swift
func takeArgs(args...) {
    print(args) //Outputs: "(x: 1, y: 2)"
}

takeArgs(x: 1, y: 2)
//the same as:
//takeArgs(args: (x: 1, y: 2))
```
Here we use syntax similar to the _named arguments_ and it only works with the functions with a single variadic parameter.

<a name="named_arguments"></a>
# Named arguments

A typical way to pass arguments to a function is to place them in order, e.g.:

```swift
func triple(x, y, z) {
    (x, y, z)
}
triple(1,2,3) //evaluates to (x: 1, y: 2, z: 3)
```

Such a way of passing arguments is called _positional_. Dy also supports passing arguments by their names (in this case an order of arguments is not important):

```swift
triple(z: 3, y: 2, x: 1) //evaluates to (x: 1, y: 2, z: 3)
```

It is possible to mix named and positional arguments:

```swift
triple(y: 2, x: 1, 3) //evaluates to (x: 1, y: 2, z: 3)
```

<a name="optional_parameters"></a>
# Optional parameters

Dy also supports optional parameters with default values - if a value is not passed than a default value is used:

```swift
func makeArray(size, element = 0) {
  var arr = []
  for x in 1..size {
      arr.add(element)
  }
  return arr
}
```

A function above creates an array filled with some values. By default it creates an array filled with zeros, e.g.
`makeArray(3)` would result in an array `[0, 0, 0]`, but `makeArray(3, 42)` would return `[42, 42, 42]`.

Default parameter values must be of a primitive type - only values of types `Integer`, `Float`, `Char`, `String`, `Bool` and `Nil` are supported.

It is also possible to use parameters with default values in variadic functions. Even functions like this are supported:

```swift
func print(values..., separator = ",", terminator = "\n") {
}
```

In this case when optional parameters are placed after three dots, they would only accept values if these values are passed by name:

```swift
print(1, 2, 3) //separator and terminator have their default values
print(1, 2, 3, terminator: ".") //terminator is ".", separator - default
```

<a name="methods"></a>
# Methods

Methods are functions that extend the behavior of types. This concept is pretty similar to methods in such languages as C#. The only real difference is that unlike C# methods in Dy can be declared "outside" of their type - even in a different module. As a result you can define new methods even for primitive types:

```swift
func Integer.Double() {
    this + this
}

12.Double() //would output 24
```

Have you noticed `this` keyword? It is also pretty similar to the C# style languages. `this` returns a reference to the instance of a type which is tied to our method.

Another important thing is that names of methods _should always start with a capital letter_. This is a naming guideline which is built into the Dyalect compiler - for example if we name the above method `double` instead of `Double` that would result in a compilation error.

In order to define a method you should use regular function declaration syntax with an additional type specification, e.g.:

```swift
func String.Reverse() { }
```

You can also fully qualify the name of a type (put a name of a module ahead):

```swift
func moduleName.TypeName.SomeAction(someArg) { }
```

By default it is possible to overload any instance method of a type. If this is not a desired behavior, you can mark your method as `final` like so:

```swift
final func String.Reverse() { }
```

<a name="callable"></a>
# Callable objects

Every object in Dy can be treated like a functor - in other words you can invoke an object (even one of the built-ins) exactly like a function. All you need to do is to implement special `Call` method like so:

```swift
func Integer.Call() {
    this + this
}

print( 14() )
```

Now integers can be called like functions! The code above would print to console the value `28`.

A `Call` method can accept any number of arguments. You can implement `Call` for both standard and custom data types.

<a name="operators"></a>
# Operators

Most of standard Dyalect operators are implemented like methods. It means that you can support these operators for your own custom types and even override standard operators - for example, provide your own version of integer addition:

```swift
func Integer +(other) { }
```

Dy allows to overload all comparison operators (`==` `!=` `>` `>=` `<=`), all arithmetic operators (`+` `-` `*` `\` `%`) including unary negation, unary plus and an inversion operator `!`. Bear in mind that subtraction and negation (as well as addition and unary plus) has the same symbolic name, and Dy distinguishes between them based on the number of parameters:

```swift
func Integer - (other) {
     //subtraction 
}

func Integer - () {
     //negation 
}
```

Dy also allows you to define (or override) type conversion operator `as`:

```swift
func Integer as Float {
    //Type conversion logic here
}
```

<a name="static_methods"></a>
# Static methods

Methods can also be static - such methods are declared using `static` keyword:

```swift
static func Array.Empty(size, default = nil) { }
```

Static methods are called against a type and not an instance. As a result static methods do not have `this` variable available.

Static methods are useful for construction of object instances. For example, this is how you can create an empty array using a static method:

```swift
var xs = Array.Empty(3, default: 0) //Evaluates to [0, 0, 0]
```

If a static method has the same name as the type it can be called using a shortcut syntax like so:

```swift
type Foo //Some type called "Foo"

static func Foo.Foo(x) { } //A method with the same name

var x = Foo.Foo(2) 
var y = Foo(2) //The same as above
```

This trick works only for static methods and is usually used to implement type constructors (see [Custom types](Custom-types) for more details).

Static methods can be overloaded in the same way as instance methods. If this is not a desired, you can mark your static method as `final` like so:

```swift
final static func Foo.NonOverloadableMethod() { }
```


<a name="properties"></a>
# Properties

Properties are special methods declared with either `get` or `set` accessors. They allow to emulate behavior of regular fields using functions. Let's create a simple property for a standard type to emulate it:

```swift
func get Array.First() { 
    this[0] when this.Length() > 0
}

func set Array.First(val) {
    this.Add(val) when this.Length() == 0 else this[0] = val
}
```

We have added a property `First` to a standard type `Array`. This property can be used to access a first element of this array.

```swift
let xs = [1,2,3]

print(xs.First) //Prints: 1 (by invoking "get Array.first")
xs.First = 11 //Invoke "set Array.first"
print(xs.First) //Prints: 11
```

It is possible to define only `get` accessor for read-only properties and even only `set` accessor for write-only properties. However the latter is not recommended.

<a name="indexers"></a>
# Indexers

Dy also allows you to define (or redefine) an indexer method. A indexer is a method that is typically used by collections to get or set an element, e.g.:

```swift
let xs = [1, 2, 3]
print(xs[1]) //Outputs: 2
xs[1] = 22
print(xs[1]) //Outputs: 22
```

It is possible to define custom behavior for an indexer like so:

```swift
type Foo()

func get Foo[index] { 
    //Your logic here
}

func set Foo[index, value] {
    //Your logic here
}
```

An indexer is represented by a pair of functions - a getter function and a setter function. You can think of an indexer as of a _default_ property of an object.

You can define only a getter, only a setter or both. A setter should have two arguments (an index that comes first and a value):

```swift
let f = Foo()
f[0] = 42

func set Foo[index, value] {
    //index is 0
    //value is 42
}
```

A getter should always have a single `index` argument. Also it is an error to define getter and setter as static functions.

<a name="abstract"></a>
# Abstract functions

An abstract function is a function that doesn't define a body, e.g.:

```swift
type Date
abstract func get Date.Year()
```

It is useful when you want to define a function or property that should to be overriden by an implementation type. If you invoke an abstract member that is not overriden a `NotImplemented` exception would be raised.

Only instance methods and properties can be declared as abstract functions.

<a name="members"></a>
# Function as data type

This type supports the following mixins: [`Functor`](Mixins#functor), [`Equatable`](Mixins#equatable), [`Show`](Mixins#show).

<a name="operators"></a>
## Supported operators

Functions support the following standard operators:
* `==` (equals)
* `!=` (not equals)
* `!` (not): always returns `false`
* `+` (composition): performs function composition similar to [`Compose`](#compose) method

You can use `+` operator instead of `Compose` function to get the similar result, e.g. `foo + bar` is an equivalent to `foo.Compose(bar)` (or `Function.Compose(foo, bar)`).

<a name="mproperties"></a>
## Properties

<a name="name"></a>
### Name

```swift
Name
```

Returns a name of function.

<a name="parameters"></a>
### Parameters

```swift
Parameters
```

Returns an array with function parameters, each parameter is represented by a tuple with the fields `name`, `hasDefault`, `default`, `varArg`:

```swift
func fn(x, y = 3, zs...) {}

for p in fn.Parameters {
    print(p.ToString())
}
```

Outputs:

```swift
(name: "x", hasDefault: false, default: nil, varArg: false)
(name: "y", hasDefault: true, default: 3, varArg: false)
(name: "zs", hasDefault: false, default: nil, varArg: true)
```

<a name="object"></a>
### Object

```swift
Object
```

Returns an instance of a type if this function is an instance method or `nil` otherwise:

```swift
let fn = "Hello".ToString
print(fn.Object) //Outputs: "Hello"
```

<a name="mmethods"></a>
## Methods

<a name="clone"></a>
## Clone

```swift
Clone()
```

Returns a shallow copy of an object. See article about [`Object`](Object#clone) for more details.

<a name="has"></a>
### Has

```swift
Has(member)
```

`Has` checks if a given object has a specified instance member - a method, property or an operator. See article about [`Object`](Object#has) for more details.

<a name="getType"></a>
### GetType
```swift
GetType()
```
Returns an instance of `TypeInfo` with type information.

<a name="toString"></a>
### ToString
```swift
ToString()
```
Returns a string representation of this instance.

<a name="apply"></a>
### Apply

```swift
Apply(parameters)
```

Partially applies a given function using a list of _named parameters_. This method clones a function and fills defaults with the given values:

```swift
func sum(x, y, z) => x + y + z

//Create defaults for "y" and "z"
let fn = sum.Apply(y: 12, z: 3)
print(fn(1)) //Outputs: 16

//This call is still possible
print(fn(1, 2, 3)) //Outputs: 3
```

<a name="compose"></a>
### Compose

```swift
Compose(other)
```
Takes a function and returns a function composition:

```swift
func sum(x, y) {
    x + y
} 
func fmt(res) {
    "result: \(res)"
}
let fun = sum.Compose(fmt)
fun(13, 14) //Evaluates to "result: 27"
```

<a name="static_methods"></a>
## Static methods

<a name="scompose"></a>
### Compose

```swift
Function.Compose(first, second)
```
Accepts two functions and returns a new function which is a composition of the first two functions:

```swift
func sum(x, y) {
    x + y
}

func fmt(res) {
    "result: \(res)"
}

let fun = Function.Compose(sum, fmt)
fun(13, 14) //Evaluates to "result: 27"
```
