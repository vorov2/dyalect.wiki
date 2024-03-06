* [Overview](#overview)
* [Standard operations](#operations)
    * [toString](#tostring)
    * [length](#length)
    * [referenceEquals](#referenceEquals)
    * [clone](#clone)
    * [rawget](#rawget)
    * [rawset](#rawset)
* [Console](#console)
    * [print](#print)
    * [setOut](#setOut)
    * [readLine](#readLine)
* [Math](#math)
    * [rnd](#rnd)
    * [round](#round) 
    * [abs](#abs)
    * [min](#min)
    * [max](#max)
    * [sign](#sign)
    * [sqrt](#sqrt)
    * [pow](#pow)
 * [Introspection](#introspection)
    * [constructorName](#constructorName)
    * [typeName](#typeName)
    * [mixins](#mixins)
    * [current](#current)
    * [caller](#caller)
    * [instanceMember](#instanceMember)
    * [staticMember](#staticMember)
* [Miscellaneous](#misc)
    * [assert](#assert)
    * [parse](#parse)
    * [eval](#eval)

<a name="overview"></a>
# Overview

All Dyalect standard functions are members of a special built-in `lang` module. Module `lang` is always implicitly referenced by all Dyalect modules, therefore all the functions listed below are directly accessible in global scope. There functions are not keywords through and you can shadown them by local declarations.

<a name="operations"></a>
# Standard operations

<a name="toString"></a>
## toString
```swift
toString(value)
```

A generic function that converts a `value` to a string using a default behavior. This function ignores all possible overrides of `ToString` method:

```swift
func Integer.ToString() => "Nothing here!"
print(12.ToString()) //Outputs: "Nothing here!"
print(toString(12)) //Outputs: "12"
```

<a name="length"></a>
## length
```swift
length(value)
```
A generic function that returns a length of a given object if length for this object can be measured. This function ignores all possible overrides of `Length` method. If a given object doesn't implement `Length` and it's length cannot be measured in a any reasonable way than this function returns `nil`.

All custom types implemented in Dy has a measurable length:

```swift
type Foo()
length(Foo()) //Evaluates to 0

type Bar(x)
length(Bar(42)) //Evaluates to 1
```

<a name="referenceEquals"></a>
## referenceEquals
```swift
referenceEquals(value, other)
```
Checks two objects for referential equality:

```swift
let xs = (1,2,3)
let ys = (1,2,3)
print(xs == ys) //Outputs "true", structural equality
print(referenceEquals(xs, ys)) //Outputs "false"
```

<a name="clone"></a>
## clone
```swift
clone(value)
```

Clones a given object by calling its `Clone` method. This function ignores all overrides of `Clone` method and invokes an original implementation of cloning for an object, which is a memberwise copy for custom types.

<a name="rawget"></a>
## rawget

```swift
rawget(values, index)
```

Invokes an indexer on a object directly, ignores all overrides. This function supports `values` of type `Tuple` and `Array`:

```swift
let xs = (1, 2, 3)
print << rawget(xs, 1) //Outputs: 2
```

<a name="rawset"></a>
## rawset

```swift
rawset(values, index, value)
```

Invokes a setter on a object directly, ignores all overrides. This function supports `values` of type `Tuple` and `Array`:

```swift
let xs = (x: 1, var y: 2, z: 3)
rawset(xs, 1, 22)
print << rawget(xs, 1) //Outputs: 22
```

<a name="console"></a>
# Console

<a name="print"></a>
## print

```swift
print(args..., separator = ",", terminator = "\n")
```

`print` is a variadic function that accepts any number of arguments (of any type), converts them to strings, concatenates and prints to console (with a new line character at the end). It can be handy when testing or debugging:

```swift
func runJob(id, mode, data) {
    print(id, mode, data, separator: ";");
    //run some job
}
```
A `separator` is an optional argument that is printed between the provided values; it can be omitted and is `","` by default. A `terminator` is an optional argument that is printed after the values, by default it is equal to a new line character `"\n"`.

<a name="setOut"></a>
## setOut

```swift
setOut(output = nil)
```

`setOut` allows to override standard output for the `print` function, e.g.:

```swift
let xs = []
setOut(str => xs.add(str))
```

Calling this function without arguments would reset output for the `print` function.

<a name="readLine"></a>
## readLine

```swift
readLine()
```

`readLine` function is used to read the input from the user.

<a name="math"></a>
# Math

<a name="rnd"></a>
## rnd

```swift
rnd(max = 2147483647, min = 0, seed = nil)
```

`rnd` function generates pseudo-random integer numbers. It is possible to provide an optional lower and an upper bound for the number and to specify a `seed` used by the pseudo-random number generator algorythm. If a `seed` is not specified it gets calculated automatically based on the current time stamp.

```swift
rnd() //generates random number with default settings
rnd(min: -30, max: 30) //generates random number with explicit bounds
```

<a name="round"></a>
## round

```round
round(number, digits = 2)
```

Rounds a floating-point value to a specified number of fractional
digits. A `digits` parameter is optional and take a value of `2` by default:

```swift
round(42.12345) //Evaluates to 42.12

round(42.12345, 4) //Evaluates to 42.1234
```

<a name="abs"></a>
## abs
```swift
abs(value)
```

Returns an absolute value of a number.

<a name="min"></a>
## min
```swift
min(x, y)
```

Returns the smaller of two numbers.

<a name="max"></a>
## max
```swift
max(x, y)
```

Returns the larger of two numbers.

<a name="sign"></a>
## sign
```swift
sign(x)
```
Returns an integer that indicates the sign of a number, e.g. `1` for a positive number, `-1` for a negative number and `0` for zero.

<a name="sqrt"></a>
## sqrt
```swift
sqrt(x)
```
Returns the square root of the number `x`.

<a name="pow"></a>
## pow
```swift
pow(x, y)
```
Returns `x` raised to the power of `y`.

<a name="introspection"></a>
# Introspection 

<a name="constructorName"></a>
## constructorName

```swift
constructorName(value)
```

Returns a name of an object constructor or `nil` if no explicit constructor was used during initialization.

```swift
type Foo()
print << costructorName(Foo()) //Outputs: "Foo"
print << costructorName(@Bar) //Outputs: "Bar"
print << costructorName(42) //Outputs: nil
```

<a name="typeName"></a>
## typeName

```swift
typeName(value)
```

Returns a name of a type as a string. Accepts both an instance of the and it's type information. The result is the same:

```swift
print << typeName(42) //Outputs: "Integer"
print << typeName(42.GetType()) //Outputs: "Integer"
```

<a name="mixins"></a>
## mixins

```swift
mixins(value)
```

Returns an array with all mixins supported by the given object.

<a name="current"></a>
## current

```swift
current()
```

Returns a reference to a current function (if called inside a function) or nil.

<a name="caller"></a>
## caller

```swift
caller()
```

Returns a reference to a caller function if any or `nil`.

```swift
func foo() {
    print("\(current().Name) is called by \(caller().Name)")
}

func bar() {
    foo()
}

bar()
```

The code above outputs a string `"foo is called by bar"`.

<a name="instanceMember"></a>
## instanceMember

```swift
instanceMember(value, name)
```

Returns a function with a given `name`, associated with a type instance (given as a `value` parameter): 

```swift
let fn = instanceMember(12, "ToString")
print << fn() //Outputs: "12"
```

<a name="staticMember"></a>
## staticMember

```swift
staticMember(value, name)
```

Returns a function with a given `name`, associated with a type (given as a `value` parameter): 

```swift
let fn = staticMember(Integer, "Parse")
print << fn("12") //Outputs: 12
```

or

```swift
let fn = staticMember(12.GetType(), "Parse")
print << fn("12") //Outputs: 12
```

<a name="misc"></a>
# Miscellaneous

<a name="assert"></a>
## assert

```swift
assert(expect = true, got)
```

`assert` function accepts two arguments, compares them and generates an exception (`AssertionFailed`) if these arguments are not equal. An `expect` parameter is `true` by default, so you can use this function to assert true statements:

```swift
let xs = [1..10]
assert(got: xs is Array)
```

You can handle this exception like so:

```swift
try {
  assert(got: false)
} catch {
  AssertionFailed() => print("Exception caught!")
}
```

<a name="parse"></a>
## parse

```swift
parse(expression)
```

`parse` function accepts a string with an expression that contains one or more literals and converts them into runtime objects:

```swift
let xs = parse("[1, 2, 3, ('c', true, 23.4), nil]")
xs //xs is an array: [1, 2, 3, ('c', true, 23. 4), nil]
```

This function accepts literals for the following types: `Nil`, `Bool`, `Char`, `String` (except of interpolated strings), `Integer`, `Float`, `Tuple`, `Array`, `Dictionary` and `Variant`. If a given string contains a different expression this function raises a `@ParsingFailed` exception.

If you want to *evaluate* a given string than you can use a function [eval](#eval) instead.

<a name="eval"></a>
## eval

```swift
eval(source, args)
```

Evaluates a given expression using a tuple `args` with arguments.

```swift
let z = eval("x + y", (x: 2, y: 3))
print(z)
```

The code above outputs `5`.