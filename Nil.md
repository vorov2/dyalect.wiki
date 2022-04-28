* [Overview](#overview)
* [Operators](#operators)
* [Methods](#methods)
* [Static properties](#static_properties)
* [Static methods](#static_methods)

<a name="overview"></a>
# Overview

Nil is is a singleton type - it
has a single immutable instance which is referenced
using a `nil` literal. For example:

```swift
let nothing = nil
```

Nil is useful in cases when no other meaningful value can be provided. For example, all variables are by default initialized with `nil`:

```swift
//This code is equivalent to the one above
var nothing
```

Also when a function doesn't explicitely return something, it in fact returns `nil`.

The data type for `nil` is called `Nil` (with a capital letter), while the only available value of this type is referenced by a `nil` keyword (with a small letter).

<a name="operators"></a>
# Operators

* `==` (equals): returns `false` for all arguments except `nil`
* `!=` (not equals): returns `true` for all arguments except `nil`
* `!` (not): always returns `true`

<a name="methods"></a>
# Methods

<a name="clone"></a>
## Clone

```swift
Clone()
```

Works as an identity method because `Nil` is immutable, e.g. `nil == nil.Clone()` would evaluate to `true`. See article about [`Object`](Object#clone) for more details.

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
Returns a string representation of this instance.

<a name="lit"></a>
## ToLiteral

```swift
ToLiteral()
```

Converts nil to a string literal, this method has the same effect as `ToString`.

<a name="static_properties"></a>
# Static properties

<a name="default"></a>
## Default

```swift
Nil.Default
```
Returns an instance of `Nil`.

<a name="static_methods"></a>
# Static methods

<a name="Nil"></a>
## Nil

```swift
Nil() //or Nil.Nil()
```
A default constructor, returns an instance of `nil`. Calling this constructor is the same as using a `nil` literal.


