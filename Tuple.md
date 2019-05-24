* [Overview](#overview)
* [Supported operators](#operators)
* [Supported methods](#methods)
* [Supported static methods](#static_methods)

<a name="overview"></a>
## Overview

Tuples are indexed arrays with a fixed size. You can't remove or add elements. Tuples are useful if you want to quickly tie up several values together, e.g. to return several values from a function and so on.

The data type name is `Tuple`.

```swift
var numbers = (1, 2, 3.4)
var misc = ("Hello", 42, true, 'Yes', 'No', 3.14)
```

Every element in tuple can have an optional label:

```swift
var point = (x: 14, y: 34)
var person = (name: "John", age: 18, gender: "Male")
```

An element of a tuple can be accessed through an indexer - either by index or by name:

```swift
var name = person["name"]
var age = person[1]
```

However be careful - if your index is out of range a runtime exception would be thrown. You can calculate the number of elements in tuple using `len()` method:

```swift
if person.len() >= 3 {
    var thirdElement = person[2]
    //something else
}
```

It is also possible to access named elements of a tuple using a "member access" syntax, e.g.:

```swift
var name = person.name
var age = person.age
```

<a name="operators"></a>
## Supported operators

Tuples support the following standard operators:
* `==` (equals)
* `!=` (not equals)
* `!` (not): always return `false`

Unlike arrays tuples support structural equality. It means that instances of tuples are compared element by element:

```swift
var t1 = (1, 2, 3)
var t2 = (1, 2, 3)
t1 == t2 //evaluates to true
```

<a name="methods"></a>
## Supported methods

Tuples support the following standard methods:

* `toString()`: formats an instance of a tuple to a string
* `len()`: calculates the length of a tuple
* `keys()`: returns all the keys (or labels) in a tuple if any, e.g.:

   ```swift
   var point = (x: 1, 2, z: 3)
   for x in point.keys() {
       print(x, terminator: " ")
   }
   ```
   outputs: `x z`.
* `iter()`: returns an instance of an `Iterator`, that can be used to loop through the elements of a tuple
* `indices()`: returns indices of all the elements in a tuple, e.g.:

   ```swift
   var pair = (1,2)
   for x in pair.indices() {
       print(x)
   }
   ```
   outputs `0 1`.
* `fst()`: returns a first element of a tuple.
* `snd()`: returns a second element of a tuple.

<a name="static_methods"></a>
## Supported static methods

* `pair(first, second)`: Creates a tuple with two elements.
* `triple(first, second, third)`: Creates a tuple with three elements.