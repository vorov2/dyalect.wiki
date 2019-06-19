* [Overview](#overview)
* [Type members](#members)
    * [Operators](#operators)
    * [Static fields](#fields)
    * [Constructors](#cons)

<a name="overview"></a>
## Overview

Boolean is a simple data type with only two values - `true` and `false`. The name of the data type is `Bool`.

```swift
var t = true
var f = false
```

Booleans are somewhat special because all other data types can be implicitely converted to booleans. In fact everything, except `0`, empty string and `nil` is treated like `true`:

```swift
var x = "string"
if x  { 
    print("x is true!")
}
```

The code above would output `"x is true!"`.

<a name="members"></a>
## Type members

<a name="operators"></a>
### Operators

Booleans support the following standard operators:

* `==` (equals)
* `!=` (not equals)
* `!` (not): translates `true` to `false` and vice versa.

<a name="fields"></a>
### Fields

<a name="default"></a>
#### default

```swift
Bool.default
```
Returns `false`.

<a name="cons"></a>
### Constructors

<a name="Bool"></a>
#### Bool

```swift
Bool(value) //or Bool.Bool(value)
```
A default constructor, converts a given `value` to a boolean.
