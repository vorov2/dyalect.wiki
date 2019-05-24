* [Overview](#overview)
* [Supported operators](#operators)
* [Supported methods](#methods)
* [Supported static methods](#static_methods)

<a name="overview"></a>
## Overview

Represents a single unicode character. Data type name is `Char`.

```swift
var c = 'A'
```

Unlike many other languages (e.g. C#) Dy doesn't treat chars as numbers, so there is no "char arithmetic".

Chars support the following escape codes:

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
## Supported operators

Chars support the following standard operators:

* `+` (add): concatenates two chars (or a char and a string). The result of this operation is always a string.
* `==` (equals)
* `!=` (not equals)
* `!` (not): always returns `false`.
* `>` (greater)
* `<` (lesser)
* `>=` (greater or equals)
* `<=` (lesser or equals)

Dy allows to compare chars and strings, e.g. `'c' == "c"` is valid and evaluates to `true`. An expression `"cc" > 'c'" is valid as well and also evaluates to `true`.

<a name="methods"></a>
## Supported methods

Char supports the following standard methods:

* `clone()`: returns self.
* `toString()`: returns a string representation of a char (similar to char literal form). This method *doesn't* convert a char to a string, but instead formats a char, e.g. `'f'.toString()` would result in a string `"'f'"`. If you want to convert a char to a string, you can add an empty string to it.
* `to(value)`: returns an iterator to the specified value:
  ```swift
  var xs = 'a'.to('d') //returns an iterator: 'a', 'b', 'c', 'd'
  ```
  This method is used to implement ranges, e.g. `['a'..'d']` is completely equivalent to `'a'.to('d')`.
* `isControl()`: checks if a character is a control character.
* `isDigit()`: checks if a character is a digit.
* `isLetter()`: checks if a character is a letter.
* `isLetterOrDigit()`: checks if a character is a letter or digit.
* `isWhiteSpace()`: checks if a character is a white space character.
* `isUpper()`: checks if a character is an upper case character.
* `isLower()`: checks if a character is a lower case character.
* `lower()`: converts a character to a lower case.
* `upper()`: converts a character to an upper case.

<a name="static_methods"></a>
## Supported static methods

Char supports the following static methods:

* `min()`: Returns the smallest possible value of a char.
* `max()`: Returns the largest possible value of a char.