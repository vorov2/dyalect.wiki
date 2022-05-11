* [Overview](#overview)
* [Operators](#operators)
* [Methods](#methods) 
* [Static properties](#static_properties)
* [Static methods](#statics)

<a name="overview"></a>
# Overview

`Guid` data type is a global unique identifier based on .NET implementation `System.Guid`.

This type supports the following mixins: [`Show`](Mixins#show), [`Equatable`](Mixins#equatable), [`Order`](Mixins#order).

<a name="operators"></a>
# Operators

`Result` support the following standard operators:
* `==` (equals)
* `!=` (not equals)
* `!` (not): always returns `false`

<a name="#methods"></a>
# Methods

<a name="clone"></a>
## Clone

```swift
Clone()
```

Works as an identity function. See article about [`Object`](Object#clone) for more details.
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
<a name="toByteArray"></a>
## ToByteArray

```swift
ToByteArray()
```

Converts an instance of `Guid` to a [ByteArray](Library.Core.ByteArray).

<a name="static_properties"></a>
# Static properties

<a name="empty"></a>
## Empty

```swift
Guid.Empty
```

Returns an empty `Guid`.

<a name="default"></a>
## Default

```swift
Guid.Default
```

Same as [Empty](#empty).

<a name="statics"></a>
# Static methods

<a name="guid"></a>
## Guid

```swift
Guid() //or Guid.Guid()
```

Generates a new unique identifier.

<a name="parse"></a>
## Parse

```swift
Guid.Parse(value)
```

Parses `Guid` from a string.

<a name="fromByteArray"></a>
## FromByteArray

```swift
Guid.FromByteArray(value)
```

Create a `Guid` from an instance of [ByteArray](Library.Core.ByteArray).
