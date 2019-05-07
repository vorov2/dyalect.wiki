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
* `split(separators...)`: splits a string using provided separator(s). Separators can be either of type `String` or of type `Char`:
    ```swift    
    var str = "Name=John;Surname=Doe"
    var arr = str.split("=", ";")
    arr //arr is ["Name", "John", "Surname", "Doe"]
    ```
* `upper()`: converts all letters in string to upper case.
* `lower()`: converts all letters in string to lower case.
* `capitalize()`: converts first letter in string to upper case.
* `startsWith(x)`: returns `true` if a string starts with `x`, otherwise - `false`.
* `endsWith(x)`: returns `true` if a string ends with `x`, otherwise - `false`.
* `trim(args...)`: removes trailing characters from a string (these characters can be provided as arguments, otherwise white space is assumed by default):
    ```swift
    " str ".trim() //returns "str"
    "!!str!!".trim('!') //returns "str"
    ```
* `trimStart(args...)`: works like `trim` but only removes trailing characters from the start of a string.
* `trimEnd(args...)`: works like `trim` but only removes trailing characters from the end of a string.
* `sub(start, len)`: returns a substring starting from index `start` with a provided length `len`. The `len` argument can be omitted (in such a case the length is calculated using formula `string.len() - start`):
    ```swift
    "abcdef".sub(2, 4) //returns "cdef"
    "qwerty".sub(4) //returns "ty"
    ```

<a name="static_methods"></a>
## Static methods

String supports the following static methods:

* `concat(args...)`: concatenates given arguments to a string:
    ```swift
    String.concat("x", '\s', "is", '\s', 42)
    ```
    The code above evaluates to a string `"x is 42"`.


