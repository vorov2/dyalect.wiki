* [Overview](#overview)
* [Type members](#members)
    * [Operators](#operators)
    * [Methods](#methods) 
    * [Static methods](#static_methods)
    * [Constructors](#cons)

<a name="overview"></a>

# Overview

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

# Type members

<a name="operators"></a>

## Operators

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

## Methods

<a name="lit"></a>

### ToLiteral

```swift
ToLiteral()
```

Converts a given char to a string literal. This method is similar to `ToString` method but appends quotes to the resulting string:

```swift
let c = 'A'
print(c.ToLiteral()) //Outputs: 'A'
```


<a name="range"></a>

### Range

```swift
Range(to = nil, step = 1)
```
Returns an iterator to the specified value:
```swift
var xs = 'a'.Range(to: 'd') //returns an iterator: 'a', 'b', 'c', 'd'
var ys = 'a'.Range(to: 'f', step: 2) //returns an iterator: 'a', 'c', 'e'
```
This method is used to implement ranges, e.g. `'a'..'d'` is completely equivalent to `'a'.Range('d')`. Also this method supports infinite ranges, if you don't specify a `to` parameter, than an infinite range is generated.

<a name="isControl"></a>

### IsControl

```swift
IsControl()
```
Checks if a character is a control character.

<a name="isDigit"></a>

### IsDigit

```swift
IsDigit()
```
Checks if a character is a digit.
<a name="isLetter"></a>

### IsLetter

```swift
IsLetter()
```
Checks if a character is a letter.

<a name="isLetterOrDigit"></a>

### IsLetterOrDigit

```swift
IsLetterOrDigit()
```
Checks if a character is a letter or digit.
<a name="isWhiteSpace"></a>

### IsWhiteSpace

```swift
IsWhiteSpace()
```
Checks if a character is a white space character.

<a name="isUpper"></a>

### IsUpper

```swift
IsUpper()
```
Checks if a character is an upper case character.

<a name="isLower"></a>

### IsLower

```swift
IsLower()
```
Checks if a character is a lower case character.

<a name="lower"></a>

### Lower

```swift
Lower()
```
Converts a character to a lower case.
<a name="upper"></a>

### Upper

```swift
Upper()
```
Converts a character to an upper case.

<a name="order"></a>

### Order

```swift
Order()
```

Returns a codepoint of the character.

<a name="static_methods"></a>

## Static methods

<a name="min"></a>

### Min

```swift
Char.Min()
```
Returns the smallest possible value of a char.
<a name="max"></a>

### Max

```swift
Char.Max()
```
Returns the largest possible value of a char.

<a name="default"></a>

### Default

```swift
Char.Default()
```
Returns `'\0'` (the same value as `Char.Min`).

<a name="cons"></a>

## Constructors

<a name="Char"></a>

### Char

```swift
Char(value) //or Char.Char(value)
```
A default constructor, creates a new instance of a character. A `value` parameter can be an `Integer`, a `Float` or a `String` (a first character is taken).