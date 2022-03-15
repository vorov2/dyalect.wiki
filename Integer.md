* [Overview](#overview)
* [Type members](#members)
    * [Operators](#operators) 
    * [Methods](#methods)
    * [Static methods](#static_methods)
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

<a name="lit"></a>
#### ToLiteral

```swift
ToLiteral()
```

Converts a given integer to a string literal, this method has the same effect as `ToString`.


<a name="isMultiple"></a>
#### IsMultiple

```swift
IsMultiple(of)
```
Tests if this integer is a multiple of a given value:

```swift
12.IsMultiple(of: 2) //Returns: true
```

<a name="static_methods"></a>
### Static methods

<a name="parse"></a>
#### Parse
```swift
Integer.Parse(value)
```

Parse a provided string or char and returns an integer. If a given value cannot be translated into integer, a `nil` value is returned.

<a name="min"></a>
#### Min

```swift
Integer.Min()
```
Returns the smallest possible value of an integer.
<a name="max"></a>
#### Max

```swift
Integer.Max()
```
Returns the largest possible value of an integer.

<a name="default"></a>
#### Default

```swift
Integer.Default()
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

