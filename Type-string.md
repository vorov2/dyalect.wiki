* [Overview](#overview)
* [Operators](#operators)
* [Methods](#methods)
* [Static methods](#static_methods)

<a name="overview"></a>
## Overview

String is a sequence of unicode characters. Dy has two literals for strings:

```swift
var first = "First literal"
var second = 'Second literal'
```

The first one supports the following escape codes:

* `\s` (white space character)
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


<a name="operators"></a>
## Operators

String supports the following standard operators:

* `+` (add): concatenates two strings (or a string and another value)
* `==` (equals)
* `!=` (not equals)
* `==` (equals)
* `!=` (not equals)
* `!` (not): always returns `true` except for the value `0`
* `>` (greater)
* `<` (lesser)
* `>=` (greater or equals)
* `<=` (lesser or equals)`

<a name="methods"></a>
## Methods

String supports the following standard methods:

* `toString()`: returns a literal form of a string
* `len()`: returns a length of a string
* `contains(x)`: returns `true` if `x` (which can be either a string or a char) is inside a string, otherwise - `false`.
* `indexOf(x)`: returns a first index of a value `x` (which can be either a string or a char) or `-1` if such a value cannot be found in a string.
* `lastIndexOf(x)`: returns a last index of a value `x` (which can be either a string or a char) or `-1` if such a value cannot be found in a string.

<a name="static_methods"></a>
## Static methods

String supports the following static methods:

* `concat(args...)`: concatenates given arguments to a string.


