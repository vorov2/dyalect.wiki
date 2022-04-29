* [Overview](#overview)
* [String interpolation](#interpolation)
* [Multiline strings](#multiline) 
* [Concatenation](#concatenation)
* [Operators](#operators)
* [Methods](#methods)
* [Static properties](#static_properties)
* [Static methods](#statics)

<a name="overview"></a>
# Overview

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
It is also possible to obtain a slice of a string (see [Slice](#slice) method) using range syntax. Slicing a string always create a new string:

```swift
let xs = "abcdef"
let slice1 = xs[1..3] //"bc"
let slice2 = xs[3..] //"def"
let slice3 = xs[..2] //"ab"
let slice4 = xs[-2..] //"ef"
```

<a name="interpolation"></a>
# String interpolation

String interpolation allows to construct a string by directly injecting expressions into a string literal. It is done in the following manner:

```swift
let x = 2
let y = 22
let str = "x = \(x), y = \(y) and (x + y) = \(x + y)"
```

The value of `str` would be `"x = 2, y = 22, and (x + y) = 24"`. String interpolation is performed by a compiler and doesn't introduce any additional performance cost.

<a name="multiline"></a>
# Multiline strings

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

<a name="concatenation"></a>
# Concatenation

There multiple ways to concatenate strings. You can use addition operators `+` for simple cases, e.g.:

```swift
let str = "first" + "second" + "third"
```

Another option is [`Concat`](#concat) method:

```swift
let str = String.Concat("first", "second", "third")
```

Strings accumulated in an array can be transformed into a single string using [`Join`](#join) method like so:

```swift
let xs = ["first", "second", "third"]
let str = String.Join(values: xs)
```

There is also a [`StringBuilder`](Library.Core.StringBuilder) class in standard library, which provides a lot of other useful routines besides concatenation:

```swift
let sb = new StringBuilder()
sb.Append("first")
sb.Append("second")
sb.Append("third")
let str = sb.ToString()
```

`StringBuilder` offers high performance string concatenation when you need to generate long strings.

Last but not least you can concatenate strings using simple juxtaposition:

```swift
let str = 
    "first"
    "second"
    "third"
print(str) //Outputs: "firstsecondthird"
```

Strings can be place on the same line or on multiple lines. Interpolation is also supported when you use this kind of string construction.

<a name="operators"></a>
# Operators

String supports the following standard operators:

* `+` (add): concatenates two strings (or a string and another value)
* `==` (equals)
* `!=` (not equals)
* `!` (not): always returns `false`
* `>` (greater)
* `<` (lesser)
* `>=` (greater or equals)
* `<=` (lesser or equals)
* `[]` (indexing): indexing operator can be used to get individual characters by their index
* `as` (casting): supports casting to `Char` (takes the first character of a string), `Integer` (attempts to convert to integer and yields `0` if conversion is unsuccessful), `Float` (attempts to convert to float and yields `0` if conversion if unsuccessful), `Tuple`, `Array`, `Iterator` and `Set`
* `in` (contains): checks whether a given character or a string is contained within this string

<a name="methods"></a>
# Methods

<a name="clone"></a>
## Clone

```swift
Clone()
```

Works as an identity method because strings are immutable. See article about [`Object`](Object#clone) for more details.

<a name="has"></a>
## Has

```swift
Has(member)
```

`Has` checks if a given object has a specified instance member - a method, property or an operator. See article about [`Object`](Object#has) for more details.

<a name="getType"></a>
## GetType
```swift
GetType()
```
Returns an instance of `TypeInfo` with type information.

<a name="toString"></a>
## ToString
```swift
ToString()
```
Returns a string representation of this instance.

<a name="lit"></a>
## ToLiteral

```swift
ToLiteral()
```

Converts a given string to a literal. This method is similar to `ToString` method but appends quotes to the resulting string:

```swift
let str = "Foo"
print(str.ToLiteral()) //Outputs: "Foo"
```

<a name="len"></a>
## Length

```swift
Length()
```
Returns a length of a string.

<a name="slice"></a>
## Slice

```swift
Slice(index = 0, size = nil)
```
Returns a substring starting from an index `start` with a length `len`. If a `len` parameter is not provided the length is calculated automatically as `string.Length() - start`.

<a name="contains"></a>
## Contains

```swift
Contains(value)
```
Returns `true` if a `value` (which can be either a string or a char) is inside of a string, otherwise - `false`.

<a name="indexOf"></a>
## IndexOf

```swift
IndexOf(value, fromIndex = 0, count = nil)
```
Returns a first index of a `value` (which can be either a string or a char) or `-1` if such a value cannot be found in a string. `fromIndex` determines an index from which to start searching (`0` by default) and `count` determines a number of characters to examine (examines all the characters after the `fromIndex` by default).

<a name="lastIndexOf"></a>
## LastIndexOf

```swift
LastIndexOf(value, fromIndex = nil, count = nil)
```
Returns a last index of a `value` (which can be either a string or a char) or `-1` if such a value cannot be found in a string. `fromIndex` determines an index from which to start searching (length of the string minus one by default) and `count` determines a number of characters to examine (examines all the characters from the end of the string to `fromIndex`).

<a name="split"></a>
## Split

```swift
Split(separators...)
```
Splits a string using provided separator(s). Separators can be either of type `String` or of type `Char`:
```swift
var str = "Name=John;Surname=Doe"
var arr = str.Split("=", ";")
arr //arr is ["Name", "John", "Surname", "Doe"]
```

<a name="upper"></a>
## Upper

```swift
Upper()
```
Converts all letters in a string to upper case.

<a name="lower"></a>
## Lower

```swift
Lower()
```
Converts all letters in a string to lower case.

<a name="capitalize"></a>
## Capitalize

```swift
Capitalize()
```
Converts first letter in a string to upper case.

<a name="startsWith"></a>
## StartsWith

```swift
StartsWith(value)
```
Returns `true` if a string starts with `value`, otherwise - `false`.

<a name="endsWith"></a>
## EndsWith

```swift
EndsWith(value)
```
Returns `true` if a string ends with `value`, otherwise - `false`.

<a name="trim"></a>
## Trim

```swift
Trim(chars...)
```
Removes trailing characters from a string (these characters can be provided as arguments, otherwise white space is assumed by default):
```swift
" str ".Trim() //returns "str"
"!!str!!".Trim('!') //returns "str"
```

<a name="trimStart"></a>
## TrimStart

```swift
TrimStart(chars...)
```
Works like `Trim` but only removes trailing characters from the start of a string.

<a name="TrimEnd"></a>
## TrimEnd

```swift
TrimEnd(chars...)
```
Works like `Trim` but only removes trailing characters from the end of a string.

<a name="substring"></a>
## Substring

```swift
Substring(index, count = nil)
```
Returns a substring starting from a given `index` with a provided length. The `count` argument can be omitted (in such a case the length is calculated as `[string].Length() - index`):
```swift
"abcdef".Substring(2, 4) //returns "cdef"
"qwerty".Substring(4) //returns "ty"
```
<a name="isEmpty"></a>
## IsEmpty

```swift
IsEmpty()
```
Returns `true` if a string is empty or includes only white space characters (`'\u0020'`), tabs (`'\t'`), carriage return (`'\r'`) or new lines (`'\n'`).

<a name="padLeft"></a>
## PadLeft

```swift
PadLeft(width, char = '\s')
```

Returns a new string that right-aligns the characters by padding them on the left with a given symbol:

```swift
var str = "12"
str.PadLeft(width: 5, char: '0') //Evaluates to "00012"
```

<a name="padRight"></a>
## PadRight

```swift
PadRight(width, char = '\s')
```

Returns a new string that left-aligns the characters by padding them on the right with a given symbol.

<a name="replace"></a>
## Replace

```swift
Replace(value, other, ignoreCase = false)
```

Replaces a given `value` with a new value. The first two arguments can be either strings or characters (otherwise a type error is generated). An `ignoreCase` arguments determines whether character casing should be ignored (not ignored by default):

```swift
"foobar".Replace(value: "FOO", with: "ZOO", ignoreCase: true) //Evaluates to "ZOObar"
```

<a name="reverse"></a>
## Reverse
```swift
Reverse()
```
Reverses a string and returns a new string.

<a name="toCharArray"></a>
## ToCharArray
```swift
ToCharArray()
```
Returns an array of chars representing this string.

<a name="remove"></a>
## Remove

```swift
Remove(index, count = nil)
```

Removes characters from a string starting from the given `index` If the second argument is not specified the characters are remove till the end of the string, otherwise a specified number of characters is removed.

```swift
"from to".Remove(3, 4) //Evaluates to "fro"
```

<a name="format"></a>
## Format

```swift
Format(values...)
```

This method is similar to the string formatting routine in .NET: it takes a format string and fills placeholders in it using the `values` provided:

```swift
let s = "{0} and {1} and {3}".Format(1, 2, 3)
print(s) //Outputs: "1 and 2 and 3"
```

<a name="toSet"></a>
## ToSet
```swift
ToSet()
```

Converts a string to [`Set`](Set):

```swift
let str = "Hello,world!"
let xs = str.ToSet()
let newStr = String(values: xs)
print(newStr) //Outputs: "Helo,wrd!"
```

<a name="static_properties"></a>
# Static properties

<a name="default"></a>
## Default

```swift
String.Default
```
Returns an empty string.

<a name="statics"></a>
## Static methods

<a name="String"></a>
## String

```swift
String(value) //or String.String(value)
```
A default constructor, creates a new instance of a string. This constructor is equivalent to a static `Concat` method.

<a name="concat"></a>
## Concat

```swift
String.Concat(values...)
```
Concatenates given arguments to a string:
```swift
String.Concat("x", '\s', "is", '\s', 42)
```
The code above evaluates to a string `"x is 42"`.

<a name="join"></a>
## Join

```swift
String.Join(values..., separator = ",")
```
Concatenates all the elements to a string, using a specified separator between each element. A comma `","` is used as a default separator.

```swift
String.Join(1, 2, 3, separator: ";") //Evaluates to "1;2;3"
```

<a name="repeat"></a>
## Repeat

```swift
String.Repeat(value, count)
```

Repeats a `value` given number of times (`count`), e.g.:

```swift
String.Repeat('*', 5) //Evaluates to "*****"
```

This method accepts only values of type `Char` as `value` and values of type `Integer` as `count`.

<a name="sformat"></a>
## Format

```swift
String.Format(template, values...)
```

Similar to the instance [Format](#Format) method but in a form of a static function.
