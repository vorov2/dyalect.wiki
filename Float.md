* [Overview](#overview)
* [Operators](#operators)
* [Methods](#methods)
* [Static properties](#static_properties)
* [Static methods](#static_methods)

<a name="overview"></a>
# Overview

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

This type supports the following mixins: [`Number`](Mixins#number), [`Order`](Mixins#order), [`Equatable`](Mixins#equatable), [`Show`](Mixins#show).

<a name="operators"></a>
# Operators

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
* `as` (casting): supports casting to `Integer`

<a name="methods"></a>
# Methods

<a name="clone"></a>
## Clone

```swift
Clone()
```

Works as an identity method because floats are immutable. See article about [`Object`](Object#clone) for more details.

<a name="has"></a>
## Has

```swift
Has(member)
```

`Has` checks if a given object has a specified instance member - a method, property or an operator. See article about [`Object`](Object#has) for more details.

<a name="getType"></a>
## GetType
```swift
GetType()
```
Returns an instance of `TypeInfo` with type information.

<a name="toString"></a>
## ToString
```swift
ToString(format = nil)
```
Returns a string representation of this instance. Accepts an optional format string - all format specifiers are the same as for numeric types in .NET.

<a name="isNaN"></a>
## IsNaN

```swift
IsNaN()
```
Returns `true` if a value is not a number, otherwise - `false`.

<a name="static_properties"></a>
# Static properties

<a name="min"></a>
## Min
```swift
Float.Min
```
Returns the smallest possible value of a float.

<a name="max"></a>
## Max

```swift
Float.Max
```
Returns the largest possible value of a float.

<a name="inf"></a>
## Infinity

```swift
Float.Infinity
```
Returns positive infinity.

<a name="default"></a>
## Default

```swift
Float.Default
```
Returns `0.0`.

<a name="static_methods"></a>
# Static methods

<a name="Float"></a>
## Float

```swift
Float(value) //or Float.Float(value)
```
A default constructor, creates a new instance of a float. A `value` parameter can be an `Integer`, a `Char` or a `String`.

<a name="parse"></a>
## Parse
```swift
Float.Parse(value)
```

Parse a provided string or char and returns a float. If a given value cannot be translated into float, `nil` is returned.


