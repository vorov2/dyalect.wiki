* [Overview](#overview)
* [Type members](#members) 
    * [Operators](#operators)
    * [Methods](#methods)
    * [Static methods](#static_methods)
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

<a name="lit"></a>
#### ToLiteral

```swift
ToLiteral()
```

Converts a given float to a string literal, this method has the same effect as `ToString`.


<a name="isNaN"></a>
#### IsNaN

```swift
IsNaN()
```
Returns `true` if a value is not a number, otherwise - `false`.

<a name="static_methods"></a>
### Static methods

<a name="parse"></a>
#### Parse
```swift
Float.Parse(value)
```

Parse a provided string or char and returns a float. If a given value cannot be translated into float, a nil value is returned.

<a name="min"></a>
#### Min
```swift
Float.Min()
```
Returns the smallest possible value of a float.
<a name="max"></a>
#### Max

```swift
Float.Max()
```
Returns the largest possible value of a float.
<a name="inf"></a>
#### Inf

```swift
Float.Inf()
```
Returns positive infinity.

<a name="default"></a>
#### Default

```swift
Float.Default()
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