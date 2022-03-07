* [Overview](#overview)
* [Methods](#methods)
    * [ToString](#toString)
    * [Clone](#clone)
    * [Has](#has)
    * [GetType](#getType)

<a name="overview"></a>
## Overview

There are several methods that are universally supported by all data types in Dyalect. It means that any Dyalect type, including user types, automatically provides a default implementation of such a method. Most of these methods can be overriden by specific types, but some of them (e.g. `Has` and `GetType`) has a universal generic implementation and can't be overriden.

This article contains a short discussion of these methods.

<a name="methods"></a>
## Methods

<a name="toString"></a>
### ToString

```swift
ToString()
```

This method doesn't accept any arguments and returns a string representation of an object. Normally a string representation is the same as an object literal, e.g. a string representation of an array `[1, 2, 3]` would be `"[1, 2, 3]"`. 

This method doesn't convert an object to a string, but returns a string representation instead. For example, a string representation of a char `A` would be `'A'` (quotes included). The same stays true for strings themselves.

<a name="clone"></a>
### Clone

```swift
Clone()
```

`Clone` is a method without arguments that returns a copy of an object. A default behavior (which may be overriden by a specific type) is to return a shallow copy.

Immutable types (such as `Integer`, `Float`, `String` and `Char`) return themselves. Other built-in types (e.g. `Array`, `Tuple`, etc.) return a shallow copy.

<a name="has"></a>
### Has

```swift
Has(member)
```

`Has` checks if a given object has a specified member. A `member` parameter expects a string, a member name:

```swift
let x = 42
x.Has("ToString") //Evaluates to true
```

In order to test whether an object supports one of the standard operators you should use actual names of the methods invoked by these operators. (See [Operators and methods](#opmethods) for more details):

```swift
12.Has("__op_plus")
```

This method has a generic implementation for all data types and cannot be overriden.

<a name="getType"></a>
### GetType

```swift
GetType()
```

`GetType` returns an object with the type information for current value. E.g. you can type check a value like so:

```swift
let x = 42
if x.GetType() == Integer {
    //Do something with an integer number
}
```

Of course you can achieve exactly the same behavior with [pattern matching](Pattern-matching):

```swift
let x = 42
if x is Integer {
    //Do something with an integer number
}
```

Type information is Dyalect is a separate type by itself, you can pass it functions, query its fields, etc.:

```swift
let t = 42.GetType()
print(t.name) //prints: Integer
print(t.code) //prints: a unique type ID
```

This method has a generic implementation for all data types and cannot be overriden.