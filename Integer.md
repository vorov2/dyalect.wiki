* [Overview](#overview)
* [Operators](#operators) 
* [Methods](#methods)
* [Static properties](#static_properties)
* [Static methods](#static_methods)

<a name="overview"></a>
# Overview

64-bit signed integer number. Data type name is `Integer`. Hexadecimal notation is also supported:

```
dy>42
42 :: Integer

dy>0x20
32 :: Integer
```

The maximum value for integer is `9,223,372,036,854,775,807`. The minimum value is `-9,223,372,036,854,775,808`.

This type supports the following mixins: [`Number`](Mixins#number), [`Order`](Mixins#order), [`Equatable`](Mixins#equatable), [`Show`](Mixins#show).

<a name="operators"></a>
# Operators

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
* `as` (casting): supports casting to `Float` 

<a name="methods"></a>
# Methods

<a name="clone"></a>
## Clone

```swift
Clone()
```

Works as an identity method because integers are immutable. See article about [`Object`](Object#clone) for more details.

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

<a name="isMultipleOf"></a>
## IsMultipleOf

```swift
IsMultipleOf(value)
```
Tests if this integer is a multiple of a given value:

```swift
12.IsMultipleOf(2) //Returns: true
```

<a name="static_properties"></a>
# Static properties

<a name="min"></a>
## Min

```swift
Integer.Min
```
Returns the smallest possible value of an integer.
<a name="max"></a>
## Max

```swift
Integer.Max
```
Returns the largest possible value of an integer.

<a name="default"></a>
## Default

```swift
Integer.Default
```
Returns `0`.


<a name="static_methods"></a>
# Static methods

<a name="Integer"></a>
## Integer

```swift
Integer(value) //or Integer.Integer(value)
```
A default constructor, creates a new instance of an integer. A `value` parameter can be a `Float` or a `Char`.

<a name="parse"></a>
## Parse
```swift
Integer.Parse(value)
```

Parse a provided string or char and returns an integer. If a given value cannot be translated into integer, a `nil` value is returned.



