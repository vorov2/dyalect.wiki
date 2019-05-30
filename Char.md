* [Overview](#overview)
* [Type members](#members)
    * [Operators](#operators)
    * [Methods](#methods)
    * [Static methods](#static_methods)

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

Dy allows to compare chars and strings, e.g. `'c' == "c"` is valid and evaluates to `true`. An expression `"cc" > 'c'" is valid as well and also evaluates to `true`.

<a name="methods"></a>
### Methods

<a name="has"></a>
#### has

```swift
has(member)
````
Returns `true` if a value has a given member.

<a name="clone"></a>
#### clone

```swift
clone()
```
This method returns the same instance of a char (characters in Dyalect are immutable types).

<a name="toString"></a>
#### toString

```swift
toString()
```
Returns a string representation of a char (similar to char literal form). This method *doesn't* convert a char to a string, but instead formats a char, e.g. `'f'.toString()` would result in a string `"'f'"`. If you want to convert a char to a string, you can add an empty string to it.

<a name="to"></a>
#### to

```swift
to(value)
```
Returns an iterator to the specified value:
```swift
var xs = 'a'.to('d') //returns an iterator: 'a', 'b', 'c', 'd'
```
This method is used to implement ranges, e.g. `['a'..'d']` is completely equivalent to `'a'.to('d')`.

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

<a name="static_methods"></a>
### Static methods

Char supports the following static methods:

<a name="min"></a>
#### Char.min

```swift
Char.min()
```
Returns the smallest possible value of a char.
<a name="max"></a>
#### Char.max

```swift
Char.max()
```
Returns the largest possible value of a char.