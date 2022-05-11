* [Overview](#overview)
* [Operators](#operators)
* [Methods](#methods) 
* [Static methods](#statics)

<a name="overview"></a>

# Overview

Regular strings in Dy are immutable, `StringBuilder` is an implementation of a mutable string which can be used for effective string manipulations.

This type supports the following mixins: [`Lookup`](Mixins#lookup), [`Show`](Mixins#show), [`Equatable`](Mixins#equatable).

<a name="operators"></a>
# Operators

`StringBuilder` support the following standard operators:
* `==` (equals)
* `!=` (not equals)
* `!` (not): always returns `false`
* `[]` (indexer): returns a character at a given index, accepts negative indices; can throw `@InvalidType` and `@IndexOutOfRange` exceptions

<a name="#methods"></a>
# Methods

<a name="clone"></a>
## Clone

```swift
Clone()
```

Returns a shallow copy of an object. See article about [`Object`](Object#clone) for more details.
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
Returns a constructed string.

<a name="length"></a>
## Length
```
Length()
```
Returns length of a constructed string.

<a name="append"></a>
## Append

```swift
Append(value)
```

Converts a given `value` to a string and appends it to the end of a constructed string. Returns the same instance of `StringBuilder` that was used to invoke this method.

<a name="appendLine"></a>
## AppendLine

```swift
AppendLine(value = "")
```

The same as `Append`, but adds a new line character to the end of the constructed string. If a `value` parameter is not provided this method simply appends a new line character.

<a name="remove"></a>
## Remove

```swift
Remove(index, count)
```

Removes a given number of characters (`count`) starting from `index`. Returns the same instance of `StringBuilder` that was used to invoke this method.

<a name="replace"></a>
## Replace

```swift
Replace(value, other)
```

Replaces a `value` substring with a new one. Returns the same instance of `StringBuilder` that was used to invoke this method.

<a name="insert"></a>
## Insert

```swift
Insert(value, index)
```

Converts a given `value` to a string and inserts it at a given `index`. Returns the same instance of `StringBuilder` that was used to invoke this method.

<a name="statics"></a>
# Static methods

```swift
StringBuilder(values...) //or StringBuilder.StringBuilder(values...)
```

Constructs an instance of a type with a sequence of `values` (values are converted to strings and concatenated to a solid string):

```swift
let sb1 = StringBuilder() //empty instance
print(sb1.ToString()) //Outputs an empty string
let sb2 = StringBuilder(1, 2, 3)
print(sb2.ToString()) //Outputs a string: "123"
```