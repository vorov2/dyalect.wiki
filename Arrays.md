![](https://img.shields.io/badge/completed-80%25-yellowgreen.svg)

* [Overview](#overview)
* [Array methods](#array_methods)

<a name="overview"></a>
## Overview

Arrays in Dyalect are dynamic indexed arrays. It means that you can remove and add elements to them. Arrays can be created using a special literal form:

```swift
var arr = [1, 2, "string", true, 42.23]
```

Arrays as well as tuples support indexing, however only indices of type `Integer` are allowed:

```swift
var str = arr[2]
var bool = arr[3]
```

<a name="array_methods"></a>
## Array methods

Arrays support the following standard methods:

* `toString()`: formats an instance of an array to a string.
* `len()`: calculate the length of an array
* `add(e)`: adds an element `e` to an array
* `insert(i, e)`: inserts an element `e` at index `i`, throws an "index out of range" exception if index is out of range
* `addRange(seq)`: add a range of elements, this method accepts either an `Iterator` or an object that can be transformed into iterator (we will talk about iterators laters, for now you can remember that tuples, strings and arrays are welcome here)
* `remove(e)`: removes an element `e` from an array, returns `true` if an element was found, otherwise - `false`
* `removeAt(i)`: removes an element at index `i`, throws an "index out of range" exception if index is out of range
* `clear()`: removes all elements from an array
* `indexOf(e)`: returns an index of the first occurence of an element `e` or `-1` if an elements wasn't found
* `lastIndexOf(e)`: returns an index of the last occurence of an element `e` or `-1` if an elements wasn't found
* `iter()`: returns an instance of an `Iterator`, that can be used to loop through the elements of an array
* `indices()`: returns an iterator with all indices in the array, e.g. the code:

   ```swift
   var xs = [1,2,3,4,5]
   for x in xs.indices() {
       print(x)
   }
   ```
   outputs `0 1 2 3 4`.