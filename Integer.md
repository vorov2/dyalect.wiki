* [Overview](#overview)
* [Type members](#members)
    * [Operators](#operators)
    * [Methods](#methods)
    * [Static methods](#static_methods)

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
## Methods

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
Returns an instace of the same integer.

<a name="toString"></a>
#### toString

```swift
toString()
```
Returns a string representation of an integer
<a name="to"></a>
#### to

```swift
to(value)`
```
Returns an iterator to the specified value:
```swift
var xs = 2.to(5) //returns an iterator with values 2, 3, 4, 5
```
This method is used to implement ranges, e.g. `[2..5]` is completely equivalent to `2.to(5)`.

<a name="static_methods"></a>
### Static methods

Integer supports the following static methods:

<a name="min"></a>
#### Integer.min

```swift
Integer.min()
```
Returns the smallest possible value of an integer.
<a name="max"></a>
#### Integer.max

```swift
Integer.max()
```
Returns the largest possible value of an integer.
  