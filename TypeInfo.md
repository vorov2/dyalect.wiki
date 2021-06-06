* [Overview](#overview)
* [Type members](#members)
    * [Operators](#operators)
    * [Properties](#props)
    * [Constructors](#cons)

<a name="overview"></a>
## Overview

`TypeInfo` is a special Dyalect type that is used to describe a type of a value. You can obtain `TypeInfo` using a method `getType` which is universally supported by all values:

```swift
let x = 42
let ti = x.getType()
```

You can also reference a type by its name, e.g.:

```swift
let ti = Integer
ti == 42.getType() //Evaluates to true
```
<a name="members"></a>
## Type members

<a name="operators"></a>
### Operators

* `==` (equals)
* `!=` (not equals)
* `!` (not): always returns `false`

<a name="props"></a>
### Properties

#### id

Returns a unique type ID:

```swift
let t = 42.getType()
t.id //Evaluates to 1
Integer.id //Evaluates to 1
```

#### name

Returns a type name (not neccessarily unique):

```swift
let t = 42.getType()
t.name //Evaluates to "Integer"
Integer.name //Evaluates to "Integer"
```
<a name="cons"></a>
### Constructors

<a name="TypeInfo"></a>
#### TypeInfo

```swift
TypeInfo(value) //or TypeInfo.TypeInfo(value)
```
A default constructor, returns type information for a given `value`.
