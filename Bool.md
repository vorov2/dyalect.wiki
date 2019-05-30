* [Overview](#overview)
* [Type members](#members)
    * [Operators](#operators)
    * [Methods](#methods)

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
As long as boolean in Dyalect is an immutable object, there is no reason to create a copy. This method  returns the same instance of a boolean.

<a name="toString"></a>
#### toString

```swift
toString()
```

Returns a string `"true"` or a string `"false"`.