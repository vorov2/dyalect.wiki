* [Overview](#overview)
* [Type members](#members)
    * [Operators](#operators)
    * [Methods](#methods)

<a name="overview"></a>
## Overview

Nil is is a singleton type - it
has a single immutable instance which is referenced
using a `nil` literal. For example:

```swift
var nothing = nil
```

Nil is useful in cases when no other meaningful value can be provided. For example, all variables are by default initialized with `nil`:

```swift
//This code is equivalent to the one above
var nothing
```

Also when a function doesn't explicitely return something, it in fact returns `nil`.

The data type for `nil` is called `Nil` (with a capital letter), while the only available value of this type is referenced by a `nil` keyword (with a small letter).

```swift
var x = true
typeof(x) == Nil //evaluates to true
```

<a name="members"></a>
## Type members

<a name="operators"></a>
### Operators

* `==` (equals): returns `false` for all arguments except `nil`
* `!=` (not equals): returns `true` for all arguments except `nil`
* `!` (not): always returns `true`

<a name="methods"></a>
### Methods

<a name="has"></a>
#### has

```swift
has(member)
````
Returns `true` if a value has a given member.

<a name="clone"></a>
#### clone

```swift
clone()
```
`nil` is a singleton value, therefore this method always returns the same single instance of `nil`.

<a name="toString"></a>
#### toString

```swift
toString()
```
Returns a string `"nil"`.