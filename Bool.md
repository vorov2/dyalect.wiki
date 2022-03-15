* [Overview](#overview)
* [Type members](#members)
    * [Operators](#operators) 
    * [Methods](#methods)
    * [Static methods](#static)
    * [Constructors](#cons)

<a name="overview"></a>

# Overview

Boolean is a simple data type with only two values - `true` and `false`. The name of the data type is `Bool`.

```swift
let t = true
let f = false
```

Booleans are somewhat special because all other data types can be implicitly converted to booleans. In fact everything, except `0`, empty string and `nil` is treated like `true`:

```swift
let x = "string"
if x { 
    print("x is true!")
}
```

The code above would output `"x is true!"`.

<a name="members"></a>

# Type members

<a name="operators"></a>

## Operators

Booleans support the following standard operators:

* `==` (equals)
* `!=` (not equals)
* `!` (not): translates `true` to `false` and vice versa.

<a name="methods"></a>

## Methods

<a name="lit"></a>

### ToLiteral

```swift
ToLiteral()
```

Converts a given boolean to a string literal, this method has the same effect as `ToString`.

<a name="cons"></a>

## Static methods

<a name="default"></a>
### Default

```swift
Bool.Default()
```
Returns `false`.

<a name="static"></a>
## Constructors

<a name="Bool"></a>
### Bool

```swift
Bool(value) //or Bool.Bool(value)
```
A default constructor, converts a given `value` to a boolean.
