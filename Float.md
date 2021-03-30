* [Overview](#overview)
* [Type members](#members)
    * [Operators](#operators)
    * [Methods](#methods)
    * [Static fields and methods](#static_methods)
    * [Constructors](#cons)

<a name="overview"></a>
## Overview

64-but singled floating point number. Data type name is `Float`. Supports scientific notation:

```
dy>12.2
12.2 :: Float

dy>1.2e-16
1.2E-16 :: Float
```

It is also possible to use `F` (or `f`) suffix to distinguish between floats and integers:

```
dy>1F
1 :: Float

dy>1
1 :: Integer
```

The maximum value is `1,7976931348623157E+308`. The minimum is `-1,7976931348623157E+308`.

<a name="members"></a>
## Type members

<a name="operators"></a>
### Operators

Float supports the following standard operators:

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
range(to = nil, step = 1.0)
```
Returns an iterator to the specified value:
```swift
var xs = 2.1.range(to = 5.1) //returns an iterator with values 2.1, 3.1, 4.1, 5.1
var ys = 0.2.range(to = 0.4, step = 0.05) //returns 0.2, 0.25, 0.3, 0.35, 0.39999999999999997
```
This method is used to implement ranges, e.g. `2.1..5.1` is completely equivalent to `2.1.range(5.1)`. Also this method supports infinite ranges, if you don't specify a `to` parameter, than an infinite range is generated.

<a name="isNaN"></a>
#### isNaN

```swift
isNaN()
```
Returns `true` if a value is not a number, otherwise - `false`.

<a name="static_methods"></a>
### Static fields and methods

<a name="min"></a>
#### min

```swift
Float.min
```
Returns the smallest possible value of a float.
<a name="max"></a>
#### max

```swift
Float.max
```
Returns the largest possible value of a float.
<a name="inf"></a>
#### inf

```swift
Float.inf
```
Returns positive infinity.

<a name="default"></a>
#### default

```swift
Float.default
```
Returns `0.0`.

<a name="cons"></a>
### Constructors

<a name="Float"></a>
#### Float

```swift
Float(value) //or Float.Float(value)
```
A default constructor, creates a new instance of a float. A `value` parameter can be an `Integer` or a `Char`.