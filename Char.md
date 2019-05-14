* [Overview](#overview)
* [Operators](#operators)
* [Methods](#methods)

<a name="overview"></a>
## Overview

Represents a single unicode character:

```swift
var c = 'A'
```

Dy unline other languages (e.g. C#) doesn't treat chars as numbers, so there is no "char arithmetic".

Chars in do support the following escape codes:

* `\s` (white space character)
* `\t` (tab character)
* `\r` (line feed)
* `\n` (new line)
* `\'` (single quote character)
* `\"` (double quote character)
* `\0` (a zero byte)
* `\\` (slash)
* `\uХХХХ` (unicode character with code ХХХХ)

<a name="operators"></a>
## Operators

Char supports the following standard operators:

* `+` (add): concatenates two chars (or a char and a string). The result of this operation is always a string.
* `==` (equals): chars are equal only to chars
* `!=` (not equals)
* `!` (not): always returns `false`.
* `>` (greater): comparison operators only compare one char to another char
* `<` (lesser)
* `>=` (greater or equals)
* `<=` (lesser or equals)

<a name="methods"></a>
## Methods

Char supports the following standard methods:

* `toString()`: returns a string representation of a char (similar to char literal form). This method *doesn't* convert a char to a string, but instead formats a char, e.g. `'f'.toString()` would result in a string `"'f'"`. If you want to convert a char to a string, you can add an empty string to it.