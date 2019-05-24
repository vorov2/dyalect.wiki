* [Overview](#overview)
* [Supported operators](#operators)
* [Supported methods](#methods)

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

<a name="operators"></a>
## Supported operators

Booleans support the following standard operators:

* `==` (equals)
* `!=` (not equals)
* `!` (not): translates `true` to `false` and vice versa.

<a name="methods"></a>
## Supported methods

Booleans support the following standard methods:

* `clone()`: returns self.
* `toString()`: returns a string `"true"` or a string `"false"`