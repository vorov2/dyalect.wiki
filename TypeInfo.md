* [Overview](#overview)
* [Operators](#operators)
* [Fields](#props)
* [Static methods](#statics) 

<a name="overview"></a>
# Overview

`TypeInfo` is a special Dyalect type that is used to describe a type of a value. You can obtain `TypeInfo` using a method `GetType` which is universally supported by all values:

```swift
let x = 42
let ti = x.GetType()
```

You can also reference a type by its name, e.g.:

```swift
let ti = Integer
ti == 42.GetType() //Evaluates to true
```

<a name="operators"></a>
# Operators

* `==` (equals)
* `!=` (not equals)
* `!` (not): always returns `false`

<a name="statics"></a>
# Static methods

<a name="has"></a>
## Has

```swift
Has(member)
```

Checks if a given type has a specified _static_ member - a method, property or an operator. See article about [`Object`](Object#has) for more details.

<a name="TypeInfo"></a>
## TypeInfo

```swift
TypeInfo(value) //or TypeInfo.TypeInfo(value)
```

A default constructor, returns type information for a given `value`.
