* [Overview](#overview)
* [Operators](#operators)
* [Methods](#methods) 
* [Static methods](#statics)

<a name="overview"></a>
# Overview

`Regex` type enables support for regular expressions. You can use this type to perform search and replace. The implementation is based on the .NET `System.Text.RegularExpression` engine.

This type supports the following mixins: [`Show`](Mixins#show), [`Equatable`](Mixins#equatable).

<a name="operators"></a>
# Operators

`Regex` support the following standard operators:
* `==` (equals)
* `!=` (not equals)
* `!` (not): always returns `false`

<a name="#methods"></a>
# Methods

<a name="clone"></a>
## Clone

```swift
Clone()
```

Works as an identity function. See article about [`Object`](Object#clone) for more details.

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

<a name="match"></a>
## Match

```swift
Match(input, index = 0, count = nil)
```

Searches the `input` string for the first occurrence of a regular expression, beginning at the specified starting position (`index`) and searching only the specified number of characters (`count`). If `count` is not specified than search is performed until the end of input string is met.

This method returns a tuple with the following structure:

```swift
(
    index: Integer, //An index of the captured substring
    value: String, //Captured substring
    length: Integer, //Length of the captured substring
    name: String, //Name of the capturing group
    success: Bool, //Indicates whether a match was a success
    captures: //Array
    [ 
        (
            index: Integer, //An index of the captured substring
            value: String, //Captured substring
            length: Integer //Length of the captured substring
        )
    ]
)
```

This method can raise the following exceptions:

* `InvalidType`: when `input` is not `String`, `count` is not `Integer` or `Nil`, `index` is not `Integer`
* `IndexOutOfRange`: when `index` is out of range
* `RegexTimeout`: when a regular expression match times out

<a name="matches"></a>
## Matches

```swift
Matches(input, index = 0)
```

Searches the specified input string for all occurrences of a regular expression, beginning at the specified starting position (`index`) in the string.

This method returns an array with tuples which have the same set of fields as tuple returns from [`Match`](#match) method.

This method can raise the following exceptions:

* `InvalidType`: when `input` is not `String`, `index` is not `Integer`
* `IndexOutOfRange`: when `index` is out of range

<a name="replace"></a>
## Replace

```swift
Replace(input, replacement)
```

In a specified input string, replaces all strings that match a regular expression pattern with a specified replacement string. Returns an instance of a new string.

This method can raise the following exceptions:

* `InvalidType`: when `input` or `replacement` is not `String`
* `RegexTimeout`: when a regular expression match times out

<a name="split"></a>
## Split

```swift
Split(input, count = nil, index = 0)
```

Splits an `input` string a specified maximum number of times into an array of substrings, at the positions defined by a regular expression. `count` specifies the maximum amount of times the string can occur, `index` - the character position where the search will begin. If `count` is not specified there will be no limit, `index` equals `0` by default.

This method returns a tuple with strings.

This method can raise the following exceptions:

* `InvalidType`: when `input` is not `String`, `count` is not `Integer` or `Nil`, `index` is not `Integer`
* `IndexOutOfRange`: when `index` is out of range
* `RegexTimeout`: when a regular expression match times out

<a name="statics"></a>
# Static methods

<a name="regex"></a>
## Regex

```swift
Regex(pattern, ignoreCase = false, singleline = false, multiline = false, removeEmptyEntries = false)
//or Regex.Regex(...)
```

Constructs an instance of a type with a specified regular expression pattern. You can also specify options:

* `ignoreCase`: ignore case in pattern
* `singleline`: changes the meaning of the dot `.` so it matches every character (instead of every character except `\n`)
* `multiline`: changes the meaning of `^` and `$` so they match at the beginning and end, respectively, of any line, and not just the beginning and end of the entire string
* `removeEntryEntries`: remove empty strings in such operations as [Split](#split)
