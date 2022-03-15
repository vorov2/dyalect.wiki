* [Overview](#overview)
* [Type members](#members) 
    * [Operators](#operators)
    * [Methods](#methods)
    * [Static methods](#static_methods)
    * [Constructors](#cons)

<a name="overview"></a>
## Overview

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

<a name="members"></a>
## Type members

<a name="operators"></a>
### Operators

* `==` (equals): returns `false` for all arguments except `nil`
* `!=` (not equals): returns `true` for all arguments except `nil`
* `!` (not): always returns `true`

<a name="methods"></a>
### Methods

<a name="lit"></a>
#### ToLiteral

```swift
ToLiteral()
```

Converts nil to a string literal, this method has the same effect as `ToString`.


<a name="static_methods"></a>
### Static methods
<a name="default"></a>
#### Default

```swift
Nil.Default()
```
Returns an instance of `Nil`.

<a name="cons"></a>
### Constructors

<a name="Nil"></a>
#### Nil

```swift
Nil() //or Nil.Nil()
```
A default constructor, returns an instance of `nil`. Calling this constructor is the same as using a `nil` literal.
