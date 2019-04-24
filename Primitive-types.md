![](https://img.shields.io/badge/completed-60%25-yellow.svg)

* [Overview](#overview)
* [Nil](#nil)
* [Integer](#integer)
* [Float](#float)
* [String](#string)
* [Bool](#bool)

<a name="overview"></a>
## Primitive types overview

Dyalect comes with batteries included. And with a set of primitive types. These are:

 * `Nil` (a type that represents "nothing")
 * `Integer` (64-bit integer numbers)
 * `Float` (64-bit floating point numbers)
 * `String` (unicode strings)
 * `Bool` (booleans, true or false)

All types in Dy support special `toString` method, so you can always format them to string for display (actually Dya, Dyalect interactive console does this for you automatically):

```
dy>(12, 24).toString()
"(12, 24)" :: String
```

Let's start.

<a name="nil"></a>
### Nil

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

<a name="integer"></a>
### Integer

64-bit signed integer number. Hexadecimal notation is also supported:

```
dy>42
42 :: Integer

dy>0x20
32 :: Integer
```

The maximum value for integers is `9,223,372,036,854,775,807`. The minimum value - `-9,223,372,036,854,775,808`.

<a name="float"></a>
### Float

64-but singled floating point number. Supports scientific notation:

```
dy>12.2
12.2 :: Float

dy>1.2e-16
1.2E-16 :: Float
```

The maximum value is `1,7976931348623157E+308` (quite a lot of zeros, right?). The minimum is `-1,7976931348623157E+308`.

<a name="string"></a>
### String

String is a sequence of unicode characters. Dy has two literals for strings:

```swift
var first = "First literal"
var second = 'Second literal'
```

The first one supports the following escape codes:

* `\t` (tab character)
* `\r` (line feed)
* `\n` (new line)
* `\'` (single quote character)
* `\"` (double quote character)
* `\0` (a zero byte)
* `\\` (slash)
* `\uХХХХ` (unicode character with code ХХХХ)

The second literal doesn't support escape codes. You can put a single quote character inside such a string by doubling it (which would in fact make it a double quote character):

```swift
var second = 'A string with some ''quotes'' inside'
```

Strings support the following standard methods:
* `len()`: returns a length of a string

<a name="bool"></a>
### Bool

Booleans is a simple data type which can have only two values - `true` and `false`. 

```swift
var t = true
var f = false
```

Booleans are somewhat special because all other data types can be implicitely converted to booleans. In fact everything, except `0`, empty string and `nil` is treated like `true`.
