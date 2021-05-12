* [Overview](#overview)
* [Pattern matching constructs](#constructs)
    * [match](#match)
    * [is](#is)
    * [set](#set)
    * [for](#for)
    * [var and let](#var)
* [Patterns](#patterns)
* [Fully qualified types](#qual)

<a name="overview"></a>
## Overview

Pattern matching is a more concise and declarative way to write conditional statements. Patterns can test that a value has a certain shape and  extract information from the value. For example you can test if a value is a collection of a particular length and bind certain elements of this collection to variables.

You can combine several patterns using such constructs as `and`, `or`. Also patterns can be nested - e.g. you can test if a value can be treated as a tuple which elements has a specific constructor:

```swift
someValue is (Some(x), Some(y), Some([k, j]), None())
```

<a name="constructs"></a>
## Pattern matching constructs

<a name="match"></a>
### match

The main operator for pattern matching is `match`. `match` can be used in both expression and statement contexts and has the following syntax:

```swift
match expression {
    pattern => expression
    [ "," pattern => expression ]
}
```

`match` creates a lexical scope for each `pattern => expression` entry - and you can use variables of the same name in multiple entries. Entries are evaluated in order.

Let's take a look at a real code sample:

```swift
let tup = (1, 2, 3)
let res = match tup {
    (1, x) => x,
    (1, x, 4) => x * 4,
    (1, x, 3) => x * 3 
}
```

Here we test if a matched value is a collection of certain length and with specific items. The first pattern tests if an expression is a collection with two elements and if a first element is `1`. This is not our case as long as we have a triple. A second pattern tests if an expression is a collection with three elements where the last element is `4`. Again the match fails and we go down to the last pattern which is matches, the second item of a tuple is bound to a variable `x` and an expression `x * 3` gets evaluated.

But what happens if none of the patterns result in a successful match? A _Match failed_ exception is raised. If this is not a desired behavior you can add a default entry like so:

```swift
let res = match tup {
    (1, x) => x,
    (1, x, 4) => x * 4,
    (1, x, 3) => x * 3,
    _ => 0
}
```

The latter would match any value. By the way a simple variable binding, e.g. `x => x` would also match any value.

Patterns can be nested - you can place one pattern inside another pattern inside another pattern and so on. Also `match` expression supports guards in the following manner:

```swift
let res = match tup {
    (x, y, z) when x + y > z => x + y,
    (x, y) when y > x => y,
    x => x
}
```

<a name="is"></a>
### is

`is` operator is a short version of `match` when just a single entry is needed. The syntax is as follows:

```swift
let xs = (1, 2, 3, ['a', 'b'])

if xs is (1, _, 3, ['a', x]) {
    //Do something with x
}
```

Unlike `match` this operator never generates an exception but yields either `true` or `false` depending on the fact whether a match was a success or not. It allows you to use `is` inside conditional operators.

Patterns can be nested and you can also use `is` to declare new variables. In the example above a variable `x` would only be visible inside `if`, however in the following code:

```swift
let res = xs is (1, _, 3, ['a', x])
```

a variable `x` would become a global variable (it would accept a value of `nil` if match is not a success).

One of the typical usages of for `is` to type test values, e.g.:

```swift
if xs is Tuple {
    //Do something with xs
}
```

You can use `not` pattern in cases when you want to ensure that a value doesn't match a given pattern:

```swift
if xs is not Tuple {
    //You code goes here
}
```

(Please take into account that all types in Dyalect start with a capital letter - and that is why Dyalect can distinguish between "type test" pattern and binding pattern).

You can also use `is` to deconstruct values:

```swift
if xs is (x, y, z) {
    //Do something with x, y and z
}
```

<a name="set"></a>
### set

`set` statement allows to reassign already declared variables using pattern matching. A classical example is swapping two variables:

```swift
let x = 1
let y = 2
set (x, y) = (y, x)
print(x, y) //Outputs "2, 1"
```

Be careful though - if a pattern match fails, a _Match failed_ exception is thrown.

<a name="var"></a>
### var and let

Similarly to `set`, `var` and `let` statements allow you to declare new variables using patterns:

```swift
let [x, y] = [1..10]
print(x, y) //Outputs "1, 2"
```
`var` and `let` behave similar to `set`: if a pattern fails, a _Match failed_ exception is thrown.

<a name="for"></a>
### for

It is also possible to do pattern matching inside `for` loop. If a match fails inside `for` we simply skip to the next iteration of a loop, e.g.:

```swift
for (1, x) in [(1, 2), (2, 'F'), (3, 'S'), (1, 3), (1, 4), (1.01, true)] {
    print(x, terminator: " ")
}
```

would print `2 3 4`.

`for` cycles also support guards that can help you to write more concise and readable code:

```swift
for (x, y) in tuple when x % 2 == 0 {
    //Your code here
}
```

<a name="patterns"></a>
## Patterns

All patterns can be divided in two groups - irrefutable patterns that always match (such as name pattern that always does the binding even if the value is nil) and refutable patterns that may not match. Patterns can be nested at any level.

| Pattern            | Sample             | Description                                                            |
|--------------------|--------------------|------------------------------------------------------------------------|
|Throw away          | `_`                |Irrefutable pattern, matches any value and throws it away.              |
|Name                | `x`                |Irrefutable pattern, binds a value to a name.                           |
|As                  |`(x, y) xs`         |Irrefutable pattern, binds an expression to a name.                     |
|Group               |`(x or y) and z`   |Grouping pattern, can group other patterns.                             |
|Nil                 |`nil`               |Matches a `nil` value.                                                  |
|String              |`"foo"`             |Matches a given string.                                                 |
|Char                |`'F'`               |Matches a given character.                                              |
|Integer             |`42`                |Matches a given integer.                                                |
|Float               |`42.42`             |Matches a given floating point number.                                  |
|Bool                |`true`              |Matches a boolean value.                                                |
|Comparison          |`>2` `<=42`         |Matches if a result of a comparison operation with a literal is `true`. |
|Fixed sequence      |`(1, 2, 3)`         |Matches any collection of the specified length.                         |
|Variable sequence   |`[1, 2, 3]`         |Matches any collection which length is >= number of elements in pattern. |
|Field               |`(x: var1)`         |Matches a value with the specified field or fields and binds a field value to a variable.|
|Range               |`1..10`             |Matches if a value falls into the specified range.                      |
|Type check          |`Integer`           |Matches if a given value is of a specified type                         |
|Method check        |`.iter`             |Matches if a value has a specified method.                              |
|Constructor check   |`Array(x, y, z)`    |Matches if a value has a given constructor (and, optionally, a set of provided values.)|
|Not                 |`not x`             |Matches if a pattern `x` wasn't a match                                 |
|And                 |`x and y`            |Combines patterns using logical "and" operator.                         |
|Or                  |`x or y`          |Combines patterns using logical "or" operator.                          |

It is important to understand that all patterns in Dy are polymorphic. A _fixed sequence pattern_ would match any collection if the size of this collection equals to the number of elements in pattern:

```swift
match [1..3] {
    (x, y, z) => x + y + z
}
```

The code above would successfully match and evaluate to `6`. 

Comparison pattern allows you to use all four Dyalect comparison operators: `>` (greater), `<` (lesser), `>=` (greater or equals) and `<=` (lesser or equals). You can only run comparison against literal values such as numbers or chars:

```swift
let x = 42
if x is <0 or >42 {
    //Do something
}
```

The same inside `match` expression:

```swift
match x {
    <0 or >42 => { /* your code goes here*/ }
}
```

A _variable sequence pattern_ would match any collection which size is equal or greater than the number of elements in pattern:

```swift
match [1, 2, 3] {
    [x, y] => x + y
}
```

The code above would successfully match and evaluate to `3`.

A _field pattern_ would match any entity with the specified field and do the binding to a specified variable. You can combine several field patterns in the following manner:

```swift
match (x: 1, y: 2) {
    (x: xVar, y: yVar) => xVar = yVar
}
```

A _method check pattern_ can be used to verify if a value supports a method or an operator. In order to check for an operator an underlying method name should be used:

```swift
match someObj {
    .op_add => true //Check if an object supports + operator
}
```
See [Standard operators](Standard-operators#opmethods) for a full list of methods that are backing operators.

This pattern always starts with a dot `.` following a method name. You can also check several method using `or` pattern:

```swift
if obj is .has or .clone or .toString {
    //You logic here
}
```

A similar technique is used to check a type of a value:

```swift
match someObj {
    Integer => true //Check if an object is an integer
}
```

A type name always starts with a capital letter, e.g. the following code:

```swift
match someObj {
    integer => true
}
```

would be interpreted by Dyalect as binding of a matched value to a variable `integer`.

Of course you can use any of these constructs inside `is` expression:

```swift
if someObj is Integer {
    //some code
}
```

and combine them with `or`, `and` and `not`:

```swift
if xs is not Tuple and not Array {
    //You code goes here
}
```

A _constructor check pattern_ can be used to check if an object was created using a specified constructor function. All built-in types has a default constructor of the same as the type itself, and this constructor is always used to instantiate them. As a result it is possible to use this constructor to type check standard types.

A _constructor check pattern_ pattern looks like a function call and should always end with parens:

```swift
match [1, 2, 3] {
    Array() => true
}
```

If parens are empty than the pattern only checks if a given value was created using specified constructor. However you can use other patterns inside a constructor pattern like so:

```swift
match [1, 2, 3] {
    Array(1, x, 3) => true
}
```

Now this pattern checks if a given value was created using an `Array` constructor and has a _length_ of three elements, where the first element is `1`, the last is `3`, and the second is bound to an `x` variable.

Patterns `and` and `or` allows you to combine several pattern evaluations in one row:

```swift
match someValue {
    (.len and .get) or .iter or Sequence() => "We have a sequence"
}
```

All variable bindings inside `or` patterns are initialized with `nil` by default.

```swift
match [42] {
    Array or [x] => x
}
```

In the code sample above a pattern `Array` would successed (as along as our test value is an array), therefore an actual binding of `x` to the first element of this array would never come to fruition. As a result an `x` receives its default value - `nil`, and an our `match` expression evalutes to `nil`.


<a name="qual"></a>
## Fully qualified types

Both type check and constructor check allows you to fully qualify type name, e.g. to prepend a module name to it. This might be useful for user defined types:

```swift
//A library that defines a type Foo
import lib = directory/library_file

//Create an instance of type Foo using constructor Bar
let x = Foo.Bar(42)
if x is lib::Foo {
    print("x is Foo")
}

match x {
    lib::Foo.Bar(x) => print(x)
}
```
