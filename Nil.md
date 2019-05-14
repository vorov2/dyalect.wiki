* [Overview](#overview)
* [Operators](#operators)
* [Methods](#methods)

<a name="overview"></a>
## Overview

Nil is a very special data type. It is a singleton type - it
does have just a single immutable instance which you reference
using a special `nil` literal. For example:

```swift
var nothing = nil
```

Why do we need it? Nil is useful in cases when no other meaningful value can be used. For example, all variables are by default initialized with `nil`:

```swift
//This code is equivalent to the one above
var nothing
```

Also when a function doesn't explicitely return something, it in fact returns `nil`.

The data type for `nil` is called `Nil` (with a capital letter), while the only available value of this type is `nil` (with a small letter). Hope it doesn't create a lot of confusion:

```swift
var x = true
typeof(x) == Nil //evaluates to true
```

<a name="operators"></a>
## Operators

Nil supports the following standard operators:

* `==` (equals): returns `false` for all arguments except `nil`
* `!=` (not equals): returns `true` for all arguments except `nil`
* `!` (not): always returns `true`

<a name="methods"></a>
## Methods

Nil supports the following standard methods:

* `toString()`: returns a string `"nil"`