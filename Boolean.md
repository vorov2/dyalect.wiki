* [Overview](#overview)
* [Operators](#operators)
* [Methods](#methods)

<a name="overview"></a>
## Overview

Boolean is a simple data type with only two values - `true` and `false`. 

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

<a name="operators"></a>
## Operators

Boolean supports the following standard operators:

* `==` (equals): booleans are equal only to booleans
* `!=` (not equals)
* `!` (not)

<a name="methods"></a>
## Methods

Boolean supports the following standard methods:

* `toString()`: returns a string `"true"` or a string `"false"`