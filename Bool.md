* [Overview](#overview)
* [Operators](#operators) 
* [Methods](#methods)
* [Static properties](#static_properties)
* [Static methods](#static)

<a name="overview"></a>
# Overview

Boolean is a simple data type with only two values - `true` and `false`. The name of the data type is `Bool`.

```swift
let t = true
let f = false
```

Booleans are somewhat special because all other data types can be implicitly converted to booleans. In fact everything, except `nil` and `false` is treated as `true`:

```swift
let x = "string"
if x { 
    print("x is true!")
}
```

The code above would output `"x is true!"`.

<a name="operators"></a>
# Operators

Booleans support the following standard operators:

* `==` (equals)
* `!=` (not equals)
* `!` (not): translates `true` to `false` and vice versa
* `as` (casting): supports casting to `Integer` (`0` if `false` and `1` if `true`)

<a name="methods"></a>
# Methods

<a name="clone"></a>
## Clone

```swift
Clone()
```

Works as an identity method because booleans are immutable. See article about [`Object`](Object#clone) for more details.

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
ToString()
```
Returns a string representation of a boolean, a string `"true"` or `"false"`.

<a name="toLiteral"></a>
## ToLiteral
```swift
ToLiteral()
```

Converts a given boolean to a string literal, this method has the same implementation as `ToString`.

<a name="static_properties"></a>
# Static properties

<a name="min"></a>
## Min
```swift
Bool.Min
```
Always returns `false`.

<a name="max"></a>
## Max
```swift
Bool.Max
```
Always returns `true`.

<a name="default"></a>
## Default
```swift
Bool.Default
```
Always returns `false`.

<a name="cons"></a>
# Static methods

<a name="Bool"></a>
## Bool
```swift
Bool(value) //or Bool.Bool(value)
```
Converts a given `value` to a boolean:

```
dy>Bool("Hello, world!")
true :: Bool
```

