* [Overview](#overview)
* [Type members](#members)
    * [Operators](#operators)
    * [Methods](#methods)
    * [Static fields and methods](#static_methods)
    * [Constructors](#cons)

<a name="overview"></a>
## Overview

64-bit signed integer number. Data type name is `Integer`. Hexadecimal notation is also supported:

```
dy>42
42 :: Integer

dy>0x20
32 :: Integer
```

The maximum value for integer is `9,223,372,036,854,775,807`. The minimum value is `-9,223,372,036,854,775,808`.

<a name="members"></a>
## Type members

<a name="operators"></a>
### Operators

Integer supports the following standard operators:

* `+` (add)
* `+` (unary plus)
* `-` (subtract)
* `-` (unary negation)
* `*` (multiply)
* `/` (divide)
* `%` (remainder)
* `==` (equals)
* `!=` (not equals)
* `!` (not): always returns `false` except for the value `0`.
* `>` (greater)
* `<` (lesser)
* `>=` (greater or equals)
* `<=` (lesser or equals)

<a name="methods"></a>
### Methods

<a name="range"></a>
#### range

```swift
range(to = nil, step = 1)
```
Returns an iterator to the specified value:
```swift
var xs = 2.range(to = 5) //returns an iterator with values 2, 3, 4, 5
var ys = 2.range(to = 10, step = 2) //returns an iterator with values 2, 4, 6, 8, 10
```
This method is used to implement ranges, e.g. `2..5` is completely equivalent to `2.range(5)`. Also this method supports infinite ranges, if you don't specify a `to` parameter, than an infinite range is generated.

<a name="static_methods"></a>
### Static fields and methods

<a name="min"></a>
#### min

```swift
Integer.min
```
Returns the smallest possible value of an integer.
<a name="max"></a>
#### max

```swift
Integer.max
```
Returns the largest possible value of an integer.

<a name="default"></a>
#### default

```swift
Integer.default
```
Returns `0`.

<a name="cons"></a>
### Constructors

<a name="Integer"></a>
#### Integer

```swift
Integer(value) //or Integer.Integer(value)
```
A default constructor, creates a new instance of an integer. A `value` parameter can be a `Float` or a `Char`.

