* [Overview](#overview)
* [String interpolation](#interpolation)
* [Multiline strings](#multiline)
* [Type members](#members)
    * [Operators](#operators)
    * [Methods](#methods)
    * [Static fields and methods](#static_methods)
    * [Constructors](#cons)

<a name="overview"></a>
## Overview

String is a sequence of unicode characters. The name of a data type is `String`. Dy has a standard literal for strings:

```swift
let str = "First literal"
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

Strings support negative indices, e.g.:

```swift
let xs = "abc"
xs[-1] //returns last element of an array
xs[-3] //returns first element of an array
```
It is also possible to obtain a "slice" of a string (see [slice](#slice) method) using range syntax. Slicing a string always create a new string:

```swift
let xs = "abcdef"
let slice1 = xs[1..3] //"bc"
let slice2 = xs[3..] //"def"
let slice3 = xs[..2] //"ab"
let slice4 = xs[-2..] //"ef"
```

<a name="interpolation"></a>
## String interpolation

String interpolation allows to construct a string by directly injecting expressions into a string literal. It is done in the following manner:

```swift
let x = 2
let y = 22
let str = "x = \(x), y = \(y) and (x + y) = \(x + y)"
```

The value of `str` would be `"x = 2, y = 22, and (x + y) = 24"`. String interpolation is performed by a compiler and doesn't introduce any additional performance cost.

<a name="multiline"></a>
## Multiline strings

Dy supports the following notation for multiline strings:

```swift
let str = <[first
    second
    third]>
```

Multiline strings do not support interpolation and escape codes. However it is possible to escape the closing symbols `]>` in the following manner:

```swift
let str = <[first and  <[second]>]>]>
```

The string above is equivalent to `"first and  <[second]>"`.

Strings support negative indices, e.g.:

```swift
let xs = "foo"
xs[-1] //returns last char
xs[-3] //returns first char
```

<a name="members"></a>
## Type members

<a name="operators"></a>
### Operators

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
### Methods

<a name="len"></a>
#### len

```swift
len()
```
Returns a length of a string.

<a name="slice"></a>
#### slice

```swift
slice(start = 0, len = nil)
```
Returns a substring starting from an index `start` with a length `len`. If a `len` parameter is not provided the length is calculated automatically as `string.len() - start`.

<a name="contains"></a>
#### contains

```swift
contains(value)
```
Returns `true` if a `value` (which can be either a string or a char) is inside of a string, otherwise - `false`.

<a name="indexOf"></a>
#### indexOf

```swift
indexOf(value, fromIndex = 0, count = nil)
```
Returns a first index of a `value` (which can be either a string or a char) or `-1` if such a value cannot be found in a string. `fromIndex` determines an index from which to start searching (`0` by default) and `count` determines a number of characters to examine (examines all the characters after the `fromIndex` by default).

<a name="lastIndexOf"></a>
#### lastIndexOf

```swift
lastIndexOf(value, fromIndex = nil, count = nil)
```
Returns a last index of a `value` (which can be either a string or a char) or `-1` if such a value cannot be found in a string. `fromIndex` determines an index from which to start searching (length of the string minus one by default) and `count` determines a number of characters to examine (examines all the characters from the end of the string to `fromIndex`).

<a name="split"></a>
#### split

```swift
split(separators...)
```
Splits a string using provided separator(s). Separators can be either of type `String` or of type `Char`:
```swift
var str = "Name=John;Surname=Doe"
var arr = str.split("=", ";")
arr //arr is ["Name", "John", "Surname", "Doe"]
```

<a name="upper"></a>
#### upper

```swift
upper()
```
Converts all letters in a string to upper case.

<a name="lower"></a>
#### lower

```swift
lower()
```
Converts all letters in a string to lower case.

<a name="capitalize"></a>
#### capitalize

```swift
capitalize()
```
Converts first letter in a string to upper case.

<a name="startsWith"></a>
#### startsWith

```swift
startsWith(value)
```
Returns `true` if a string starts with `value`, otherwise - `false`.

<a name="endsWith"></a>
#### endsWith

```swift
endsWith(value)
```
Returns `true` if a string ends with `value`, otherwise - `false`.

<a name="trim"></a>
#### trim

```swift
trim(chars...)
```
Removes trailing characters from a string (these characters can be provided as arguments, otherwise white space is assumed by default):
```swift
" str ".trim() //returns "str"
"!!str!!".trim('!') //returns "str"
```

<a name="trimStart"></a>
#### trimStart

```swift
trimStart(chars...)
```
Works like `trim` but only removes trailing characters from the start of a string.

<a name="trimEnd"></a>
#### trimEnd

```swift
trimEnd(chars...)
```
Works like `trim` but only removes trailing characters from the end of a string.

<a name="substring"></a>
#### substring

```swift
substring(start, len = nil)
```
Returns a substring starting from index `start` with a provided length. The `len` argument can be omitted (in such a case the length is calculated as `string.len() - start`):
```swift
"abcdef".substring(2, 4) //returns "cdef"
"qwerty".substring(4) //returns "ty"
```
<a name="isEmpty"></a>
#### isEmpty

```swift
isEmpty()
```
Returns `true` if a string is empty or includes only white space characters (`'\u0020'`), tabs (`'\t'`), carriage return (`'\r'`) or new lines (`'\n'`).

<a name="padLeft"></a>
#### padLeft

```swift
padLeft(to, with = '\s')
```

Returns a new string that right-aligns the characters by padding them on the left with a given symbol:

```swift
var str = "12"
str.padLeft(to: 5, with: '0') //Evaluates to "00012"
```

<a name="padRight"></a>
#### padRight

```swift
padRight(to, with = '\s')
```

Returns a new string that left-aligns the characters by padding them on the right with a given symbol.

<a name="replace"></a>
#### replace

```swift
replace(value, with, ignoreCase = false)
```

Replaces a given `value` with a new value. The first two arguments can be either strings or characters (otherwise a type error is generated). An `ignoreCase` arguments determines whether character casing should be ignored (not ignored by default):

```swift
"foobar".replace(value: "FOO", with: "ZOO", ignoreCase: true) //Evaluates to "ZOObar"
```

<a name="reverse"></a>
#### reverse
```swift
reverse()
```
Reverses a string and returns a new string.

<a name="toCharArray"></a>
#### toCharArray
```swift
toCharArray()
```
Returns an array of chars representing this string.

<a name="remove"></a>
#### remove

```swift
remove(from, count = nil)
```

Removes characters from a string starting from index `from`. If the second argument is not specified the characters are remove till the end of the string, otherwise a specified number of characters is removed.

```swift
"from to".remove(3, 4) //Evaluates to "fro"
```

<a name="static_methods"></a>
### Static fields and methods

<a name="concat"></a>
#### concat

```swift
String.concat(values...)
```
Concatenates given arguments to a string:
```swift
String.concat("x", '\s', "is", '\s', 42)
```
The code above evaluates to a string `"x is 42"`.

<a name="join"></a>
#### join

```swift
String.join(values..., separator = ",")
```
Concatenates all the elements to a string, using a specified separator between each element. A `","` is used as a default separator.

```swift
String.join(1, 2, 3, separator: ";") //Evaluates to "1;2;3"
```

<a name="repeat"></a>
#### repeat

```swift
String.repeat(value, count)
```

Repeats a character (`value`) given number of times (`count`), e.g.:

```swift
String.repeat('*', 5) //Evaluates to "*****"
```

This method accepts only values of type `Char` as `value` and values of type `Integer` as `count`.

<a name="default"></a>
#### default

```swift
String.default
```
Returns an empty string.

<a name="cons"></a>
### Constructors

<a name="String"></a>
#### String

```swift
String(value) //or String.String(value)
```
A default constructor, creates a new instance of a string. This constructor is equivalent to a static `concat` method.


