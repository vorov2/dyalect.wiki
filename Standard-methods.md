* [Overview](#overview)
* [Methods](#methods)
    * [toString](#toString)
    * [clone](#clone)
    * [has](#has)

<a name="overview"></a>
## Overview

There are several methods that are universally supported by all data types in Dyalect. It means that any Dyalect type, including user type, automatically provides a default implementation of such a method. 

This article contains a short discussion of these methods.

<a name="methods"></a>
## Methods

<a name="toString"></a>
### toString

```swift
toString()
```

This method doesn't accept any arguments and returns a string representation of an object. Normally a string representation is the same as an object literal, e.g. a string representation of an array `[1, 2, 3]` would be `"[1, 2, 3]"`.

<a name="clone"></a>
### clone

```swift
clone()
```

`clone` is a method without arguments which returns a copy of an object. A default behavior (which may be overriden in particular types) is to return a shallow copy.

<a name="has"></a>
### has

```swift
has(member)
```

`has` checks if a given objects has a specified member. A `member` parameter expect a string, member name:

```swift
var x = 42
x.has("toString") //Evaluates to true
```