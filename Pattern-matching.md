* [Overview](#overview)
* [Pattern matching constructs](#constructs)
    * [match](#match)
    * [set](#set)
    * [for](#for)
    * [var and const](#var)
* [Patterns](#patterns)

<a name="overview"></a>
## Overview

Pattern matching is a more concise and declarative way to write conditional statements. Patterns can test that a value has a certain shape and  extract information from the value. For example you can test if a value is a collection of a particular length and bind certain elements of this collection to variables.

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
var tup = (1, 2, 3)
var res = match tup {
    (1, x) => x,
    (1, x, 4) => x * 4,
    (1, x, 3) => x * 3 
}
```

Here we test if a matched value is a collection of certain length and with specific items. The first pattern tests if an expression is a collection with two elements and if a first element is `1`. This is not our case as long as we have a triple. A second pattern tests if an expression is a collection with three elements where the last element is `4`. Again the match fails and we go down to the last pattern which is matches, the second item of a tuple is bound to a variable `x` and an expression `x * 3` gets evaluated.

But what happens if none of the patterns result in a successful match? A "match failed" exception is raised. If this is not a desired behavior you can add a default entry like so:

```swift
var res = match tup {
    (1, x) => x,
    (1, x, 4) => x * 4,
    (1, x, 3) => x * 3,
    _ => 0
}
```

The latter would match any value. By the way a simple variable binding, e.g. `x => x` would also match any value.

Patterns can be nested - you can place one pattern inside another pattern inside another pattern and so on. Also `match` expression supports guards in the following manner:

```swift
var res = match tup {
    (x, y, z) when x + y > z => x + y,
    (x, y) when y > x => y,
    x => x
}
```

<a name="set"></a>
### set

`set` statement allows to reassign already declared variables using pattern matching. A classical example is swapping two variables:

```swift
var x = 1
var y = 2
set (x, y) = (y, x)
print(x, y) //Outputs "2, 1"
```

Be careful though - if a pattern match fails, a _Match failed_ exception is thrown.

<a name="var"></a>
### var and const

Similarly to `set`, `var` and `const` statements allow you to declare new variables using patterns:

```swift
var [x, y] = [1..10]
print(x, y) //Outputs "1, 2"
```
`var` and `const` behave similar to `set`: if a pattern match fails, a _Match failed_ exception is thrown.

<a name="for"></a>
### for

It is also possible to do pattern matching inside `for` loop. If a match fails inside `for` we simply skip to the next iteration of a loop, e.g.:

```swift
for (1, x) in [(1, 2), (2, 'F'), (3, 'S'), (1, 3), (1, 4), (1.01, true)] {
    print(x, terminator: " ")
}
```

would print `2 3 4`.

<a name="patterns"></a>
## Patterns

All patterns can be divided in two groups - irrefutable patterns that always match (such as name pattern that always does the binding even if the value is nil) and refutable patterns that may not match. Patterns can be nested at any level.

| Pattern            | Sample             | Description                                                            |
|--------------------|--------------------|------------------------------------------------------------------------|
|Throw away          | `_`                |Irrefutable pattern, matches any value and throws it away.              |
|Name                | `x`                |Irrefutable pattern, binds a value to a name.                           |
|As                  |`(x, y) as xs`      |Irrefutable pattern, binds an expression to a name.                     |
|Group               |`(x && y) \|\| z`   |Grouping pattern, can group other patterns.                             |
|Nil                 |`nil`               |Matches a `nil` value.                                                  |
|String              |`"foo"`             |Matches a given string.                                                 |
|Char                |`'F'`               |Matches a given character.                                              |
|Integer             |`42`                |Matches a given integer.                                                |
|Float               |`42.42`             |Matches a given floating point number.                                  |
|Bool                |`true`              |Matches a boolean value.                                                |
|Tuple               |`(1, 2, 3)`         |Matches any collection of the specified length.                         |
|Array               |`[1, 2, 3]`         |Matches any collection which length is >= number of elements in patern. |
|Record              |`(x: var1, y: var2)`|Matches a value with the specified fields.                              |
|Range               |`1..10`             |Matches if a value falls into the specified range.                      |
|Method check        |`.iter?`            |Matches if a value has a specified method.
|And                 |`x && y`            |Combines patterns using logical "and" operator.                         |
|Or                  |`x \|\| y`          |Combines patterns using logical "or" operator.                          |

It is important to understand that all patterns in Dy are polymorphic. A _tuple_ pattern would match any collection if the size of this collection equals to the number of elements in pattern:

```swift
match [1..3] {
    (x, y, z) => x + y + z
}
```

The code above would successfully match and evaluate to `6`. 

An _array_ pattern would match any collection which size is equal or greater than the number of elements in pattern:

```swift
match [1, 2, 3] {
    [x, y] => x + y
}
```

The code above would successfully match and evaluate to `3`.

A _record_ pattern would match any entity with specified fields and so on.

A _method check_ pattern can be used to verify if a value supports not only standard and custom methods but also built-in Dyalect operators. (See [Standard operators](Standard-operators#opmethods) for more details):

```swift
match someObj {
    .op_add? => true //Check if an object supports + operator
}
```
