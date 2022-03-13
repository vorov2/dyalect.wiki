* [Overview](#overview)
* [Type members](#members)
    * [Operators](#operators)
    * [Fields](#props)
    * [Constructors](#cons) 

<a name="overview"></a>
## Overview

`TypeInfo` is a special Dyalect type that is used to describe a type of a value. You can obtain `TypeInfo` using a method `GetType` which is universally supported by all values:

```swift
let x = 42
let ti = x.GetType()
```

You can also reference a type by its name, e.g.:

```swift
let ti = Integer
ti == 42.GetType() //Evaluates to true
```
<a name="members"></a>
## Type members

<a name="operators"></a>
### Operators

* `==` (equals)
* `!=` (not equals)
* `!` (not): always returns `false`

<a name="props"></a>
### Fields

#### code

Returns a unique type ID:

```swift
let t = 42.GetType()
t.code //Evaluates to 2
Integer.code //Evaluates to 2
```

#### name

Returns a type name (not neccessarily unique):

```swift
let t = 42.GetType()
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
