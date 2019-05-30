* [Overview](#overview)
* [Type members](#members)
    * [Operators](#operators)
    * [Methods](#methods)
    * [Static methods](#static_methods)

<a name="overview"></a>
## Overview

64-but singled floating point number. Data type name is `Float`. Supports scientific notation:

```
dy>12.2
12.2 :: Float

dy>1.2e-16
1.2E-16 :: Float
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

<a name="has"></a>
#### has

```swift
has(member)
````
Returns `true` if a value has a given member.

<a name="clone"></a>
#### clone

```swift
clone()
```
Returns an instance of the same float (floats in Dy are immutable).

<a name="toString"></a>
#### toString

```swift
toString()
```
Returns a string representation of a float
<a name="to"></a>
#### to

```swift
to(value)
```
Returns an iterator to the specified value:
```swift
var xs = 2.1.to(5.1) //returns an iterator with values 2.1, 3.1, 4.1, 5.1
```
This method is used to implement ranges, e.g. `[2.1..5.1]` is completely equivalent to `2.1.to(5.1)`.
<a name="isNaN"></a>
#### isNaN

```swift
isNaN()
```
Returns `true` if a value is not a number, otherwise - `false`.

<a name="static_methods"></a>
### Static methods

<a name="min"></a>
#### Float.min

```swift
Float.min()
```
Returns the smallest possible value of a float.
<a name="max"></a>
#### Float.max

```swift
Float.max()
```
Returns the largest possible value of a float.
<a name="inf"></a>
#### Float.inf

```swift
Float.inf()
```
Returns positive infinity.