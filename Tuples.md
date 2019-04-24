![](https://img.shields.io/badge/completed-50%25-yellow.svg)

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

Tuples support the following standard methods:

* `len()`: calculate the length of a tuple
