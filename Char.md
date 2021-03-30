* [Overview](#overview)
* [Type members](#members)
    * [Operators](#operators)
    * [Methods](#methods)
    * [Static fields and methods](#static_methods)
    * [Constructors](#cons)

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

<a name="members"></a>
## Type members

<a name="operators"></a>
### Operators

Chars support the following standard operators:

* `+` (add): concatenates two chars (or a char and a string). The result of this operation is always a string.
* `==` (equals)
* `!=` (not equals)
* `!` (not): always returns `false`.
* `>` (greater)
* `<` (lesser)
* `>=` (greater or equals)
* `<=` (lesser or equals)

Dy allows to compare chars and strings, e.g. `'c' == "c"` is valid and evaluates to `true`. An expression `"cc" > 'c'` is valid as well and also evaluates to `true`.

<a name="methods"></a>
### Methods

<a name="range"></a>
#### range

```swift
range(to = nil, step = 1)
```
Returns an iterator to the specified value:
```swift
var xs = 'a'.range(to = 'd') //returns an iterator: 'a', 'b', 'c', 'd'
var ys = 'a'.range(to = 'f', step = 2) //returns an iterator: 'a', 'c', 'e'
```
This method is used to implement ranges, e.g. `'a'..'d'` is completely equivalent to `'a'.range('d')`. Also this method supports infinite ranges, if you don't specify a `to` parameter, than an infinite range is generated.

<a name="isControl"></a>
#### isControl

```swift
isControl()
```
Checks if a character is a control character.

<a name="isDigit"></a>
#### isDigit

```swift
isDigit()
```
Checks if a character is a digit.
<a name="isLetter"></a>
#### isLetter

```swift
isLetter()
```
Checks if a character is a letter.

<a name="isLetterOrDigit"></a>
#### isLetterOrDigit

```swift
isLetterOrDigit()
```
Checks if a character is a letter or digit.
<a name="isWhiteSpace"></a>
#### isWhiteSpace

```swift
isWhiteSpace()
```
Checks if a character is a white space character.

<a name="isUpper"></a>
#### isUpper

```swift
isUpper()
```
Checks if a character is an upper case character.

<a name="isLower"></a>
#### isLower

```swift
isLower()
```
Checks if a character is a lower case character.

<a name="lower"></a>
#### lower

```swift
lower()
```
Converts a character to a lower case.
<a name="upper"></a>
#### upper

```swift
upper()
```
Converts a character to an upper case.

<a name="order"></a>
#### order

```swift
order()
```

Returns a codepoint of the character.

<a name="static_methods"></a>
### Static fields and methods

<a name="min"></a>
#### min

```swift
Char.min
```
Returns the smallest possible value of a char.
<a name="max"></a>
#### max

```swift
Char.max
```
Returns the largest possible value of a char.

<a name="default"></a>
#### default

```swift
Char.default
```
Returns `'\0'` (the same value as `Char.min`).

<a name="cons"></a>
### Constructors

<a name="Char"></a>
#### Char

```swift
Char(value) //or Char.Char(value)
```
A default constructor, creates a new instance of a character. A `value` parameter can be an `Integer`, a `Float` or a `String` (a first character is taken).