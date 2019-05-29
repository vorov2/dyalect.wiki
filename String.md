* [Overview](#overview)
* [String interpolation](#interpolation)
* **Type members**
    * [Operators](#operators)
    * [Methods](#methods)
    * [Static methods](#static_methods)

<a name="overview"></a>
## Overview

String is a sequence of unicode characters. The name of a data type is `String`. Dy has a standard literal for strings:

```swift
var str = "First literal"
```

Strings support the following escape codes:

* `\s` (white space character)
* `\t` (tab character)
* `\r` (line feed)
* `\n` (new line)
* `\'` (single quote character)
* `\"` (double quote character)
* `\0` (a zero byte)
* `\\` (slash)
* `\uХХХХ` (unicode character with code ХХХХ)
* `\(...)` (string interpolation)

An empty string (a string of a zero length or a string that includes only white space characters (`'\u0020'`), tabs (`'\t'`), carriage return (`'\r'`) or new lines (`'\n'`)) will be treated in an appropriate context as `false`. All other strings are treated as `true`:

```swift
"" == false //evaluates to true
"\t" == false //evaluates to true
"Hello" == true //evaluates to true
```

<a name="interpolation"></a>
## String interpolation

String interpolation allows to construct a string by directly injecting expressions into a string literal. It is done in the following manner:

```swift
var x = 2
var y = 22
var str = "x = \(x), y = \(y) and (x + y) = \(x + y)"
```

The value of `str` would be `"x = 2, y = 22, and (x + y) = 24"`. String interpolation is performed by a compiler and doesn't introduce any additional performance cost.

<a name="operators"></a>
## Supported operators

String supports the following standard operators:

* `+` (add): concatenates two strings (or a string and another value)
* `==` (equals)
* `!=` (not equals)
* `!` (not): returns `true` if `isEmpty()` method returns `true`, otherwise - `false`.
* `>` (greater)
* `<` (lesser)
* `>=` (greater or equals)
* `<=` (lesser or equals)

<a name="methods"></a>
## Supported methods

Strings support the following standard methods:

* `clone()`: returns self.
* `toString()`: returns a literal form of a string
* `len()`: returns a length of a string
* `contains(value)`: returns `true` if a `value` (which can be either a string or a char) is inside of a string, otherwise - `false`.
* `indexOf(value, fromIndex = 0, count = nil)`: returns a first index of a `value` (which can be either a string or a char) or `-1` if such a value cannot be found in a string. `fromIndex` determines an index from which to start searching (`0` by default) and `count` determines a number of characters to examine (examines all the characters after the `fromIndex` by default).
* `lastIndexOf(value, fromIndex = nil, count = nil)`: returns a last index of a `value` (which can be either a string or a char) or `-1` if such a value cannot be found in a string. `fromIndex` determines an index from which to start searching (length of the string minus one by default) and `count` determines a number of characters to examine (examines all the characters from the end of the string to `fromIndex`).
* `split(separators...)`: splits a string using provided separator(s). Separators can be either of type `String` or of type `Char`:
    ```swift    
    var str = "Name=John;Surname=Doe"
    var arr = str.split("=", ";")
    arr //arr is ["Name", "John", "Surname", "Doe"]
    ```
* `upper()`: converts all letters in a string to upper case.
* `lower()`: converts all letters in a string to lower case.
* `capitalize()`: converts first letter in a string to upper case.
* `startsWith(value)`: returns `true` if a string starts with `value`, otherwise - `false`.
* `endsWith(value)`: returns `true` if a string ends with `value`, otherwise - `false`.
* `trim(chars...)`: removes trailing characters from a string (these characters can be provided as arguments, otherwise white space is assumed by default):
    ```swift
    " str ".trim() //returns "str"
    "!!str!!".trim('!') //returns "str"
    ```
* `trimStart(chars...)`: works like `trim` but only removes trailing characters from the start of a string.
* `trimEnd(chars...)`: works like `trim` but only removes trailing characters from the end of a string.
* `sub(start, len = nil)`: returns a substring starting from index `start` with a provided length. The `len` argument can be omitted (in such a case the length is calculated as `string.len() - start`):
    ```swift
    "abcdef".sub(2, 4) //returns "cdef"
    "qwerty".sub(4) //returns "ty"
    ```
* `isEmpty()`: returns `true` if a string is empty or includes only white space characters (`'\u0020'`), tabs (`'\t'`), carriage return (`'\r'`) or new lines (`'\n'`).

<a name="static_methods"></a>
## Supported static methods

String supports the following static methods:

* `concat(values...)`: concatenates given arguments to a string:
    ```swift
    String.concat("x", '\s', "is", '\s', 42)
    ```
    The code above evaluates to a string `"x is 42"`.
* `join(values..., separator = ",")`: concatenates all the elements to a string, using a specified separator between each element. A `","` is used as a default separator:
    ```swift
    String.join(1, 2, 3, separator: ";") //Evaluates to "1;2;3"
    ```


