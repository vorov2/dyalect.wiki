* [Overview](#overview)
* [Methods](#methods)
    * [op_eq (==)](#op_eq)
    * [op_neq (!=)](#op_neq)
    * [op_not (!)](#op_not)
    * [toString](#toString)
    * [clone](#clone)
    * [has](#has)
    * [getType](#getType)

<a name="overview"></a>
## Overview

There are several methods that are universally supported by all data types in Dyalect. It means that any Dyalect type, including user types, automatically provides a default implementation of such a method. Most of these methods can be overriden by specific types, byt some of them (e.g. `has` and `getType`) has a universal generic implementation and can't be overriden.

This article contains a short discussion of these methods.

<a name="methods"></a>
## Methods

<a name="op_eq"></a>
### op_eq (==)

```swift
op_eq(other)
```

The method `op_eq` is used to test if a given value equals another value. It has a default implementation (reference comparison) for all objects. However this implementation might be overriden. For example, tuples support structured equality. The same stays true for all primitive immutable type. E.g. `42 == 42` evaluates to `true`, however `[42] == [42]` (array comparison) evaluates to `false`.

Normally `op_eq` method is not called directly but invoked using an infix operator, e.g. `x.op_eq(y)` is equivalent to `x == y`.

<a name="op_neq"></a>
### op_neq (!=)

```swift
op_neq(other)
```

The method `op_neq` is used to test if a given value is not equal to another value. Normally this method is not called directly but invoked using an infix operator, e.g. `x.op_neq(y)` is equivalent to `x != y`.

<a name="op_not"></a>
### op_not (!)

```swift
op_not()
```

The method `op_not` is used to inverse a value, e.g. if a value equals `true`, this method returns `false` and vice verse. For types other than booleans it does an implicit conversion to a boolean. Basically any value except `false`, empty string, zero and `nil` is converted to `true`.

Normally `op_not` method is not called directly but invoked using a prefix operator, e.g. `x.op_not()` is equivalent to `!x`.

<a name="toString"></a>
### toString

```swift
toString()
```

This method doesn't accept any arguments and returns a string representation of an object. Normally a string representation is the same as an object literal, e.g. a string representation of an array `[1, 2, 3]` would be `"[1, 2, 3]"`. 

This method doesn't convert an object to a string, but returns a string representation instead. For example, a string representation of a char `A` would be `'A'` (quotes included). The same stays true for strings themselves.

<a name="clone"></a>
### clone

```swift
clone()
```

`clone` is a method without arguments that returns a copy of an object. A default behavior (which may be overriden by a specific type) is to return a shallow copy.

Immutable types (such as `Integer`, `Float`, `String` and `Char`) return themselves. Other built-in types (e.g. `Array`, `Tuple`, etc.) return a shallow copy.

<a name="has"></a>
### has

```swift
has(member)
```

`has` checks if a given object has a specified member. A `member` parameter expects a string, a member name:

```swift
let x = 42
x.has("toString") //Evaluates to true
```

In order to test whether an object supports one of the standard operators you should use actual names of the methods invoked by these operators. (See [Operators and methods](#opmethods) for more details):

```swift
12.has("op_plus")
```

This method has a generic implementation for all data types and cannot be overriden.

<a name="getType"></a>
### getType

```swift
getType()
```

`getType` returns an object with the type information for current value. E.g. you can type check a value like so:

```swift
let x = 42
if x.getType() == Integer {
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
let t = 42.getType()
print(t::name) //prints: Integer
print(t::id) //prints: 1 (a unique type ID)
```

This method has a generic implementation for all data types and cannot be overriden.