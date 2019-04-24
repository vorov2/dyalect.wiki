![](https://img.shields.io/badge/completed-70%25-yellowgreen.svg)

* [Overview](#overview)
* [Tuple methods](#tuple_methods)

<a name="overview"></a>
## Overview

Tuples are indexed arrays with a fixed size so that you can't remove an element from tuple or add an element to it. Tuples are useful if you want, for example, to quickly tie up several values together, to return several values from a function and so on.

```swift
var numbers = (1, 2, 3.4)
var misc = ("Hello", 42, true, 'Yes', 'No', 3.14)
```

Every element in tuple can have an optional label:

```swift
var point = (x: 14, y: 34)
var person = (name: "John", age: 18, gender: "Male")
```

An element of a tuple can be access through an indexer - either by index or by name:

```swift
var name = person["name"]
var age = person[1]
```

However be careful - if your index is out of range a runtime exception would be thrown. You can calculate the number of elements in tuple using `#` operator:

```swift
if #person >= 3 {
    var thirdElement = person[2]
    //something else
}
```
<a name="tuple_methods"></a>
## Tuple methods

Tuples support the following standard methods:

* `toString()`: formats an instance of a tuple to a string
* `len()`: calculate the length of a tuple
* `keys()`: returns all the keys (or labels) in a tuple if any, e.g.:

   ```swift
   var point = (x: 1, 2, z: 3)
   for x in point.keys() {
       print(x)
   }
   ```
   outputs `"x" "z"`.
* `iter()`: returns an instance of an `Iterator`, that can be used to loop through the elements of a tuple
* `indices()`: returns indices of all the elements in a tuple, e.g.:

   ```swift
   var pair = (1,2)
   for x in pair.indices() {
       print(x)
   }
   ```
   outputs `0 1`.
