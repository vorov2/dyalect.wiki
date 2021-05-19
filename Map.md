* [Overview](#overview)
* [Type members](#members)
    * [Operators](#operators)
    * [Methods](#methods)
    * [Static methods](#static_methods)
    * [Constructors](#cons)

<a name="overview"></a>
## Overview

Maps (also known as dictionaries) represent a collection of key/value pairs that are organized based on the hash code of the key.

Maps can be created using a constructor, e.g.

```swift
let m1 = Map() //An empty map
let m2 = Map.fromTuple( (x: 1, y: 2 ) ) //Map initialized from a tuple
```

Keys in maps can be of any type including [custom types](Custom-types).

Maps support indexing and you can use indexes to obtain and add/assign elements in the following manner:

```swift
let map = Map()
map["x"] = 1 //Adds a new item, same as: map.add("x", 1)
map["x"] = 2 //Change an existing item
print(map["x"]) //Outputs: 2
```

You can also pattern match a dictionary using a record pattern like so:

```swift
match map {
    (x: varX, y: varY) => {
        print(varX + varY) //prints: 3
    }
}
```

<a name="members"></a>
## Type members

<a name="operators"></a>
### Operators

Maps support the following standard operators:
* `==` (equals)
* `!=` (not equals)
* `!` (not): always returns `false`

Bear in mind that maps are always compared by reference, e.g.:

```swift
let xs = Map.fromTuple((x = 1, y = 2))
let ys = Map.fromTuple((x = 1, y = 2))
xs == ys //evaluates to false
```

<a name="methods"></a>
### Methods

<a name="len"></a>
#### len

```swift
len()
```
Calculates the number of elements in the map.

<a name="add"></a>
#### add

```swift
add(key, value)
```

Adds an element with the specified key and value into the map.

<a name="tryAdd"></a>
#### tryAdd

```swift
tryAdd(key, value)
```
Makes an attempt to add an element with the specified key and value into the
map and returns `true` if an element was added or `false` if it wasn't.

<a name="tryGet"></a>
#### tryGet

```swift
tryGet(key)
```

Attempts to obtain an element with the specified key and returns its value if
such a key is present in the map, otherwise returns `nil`:

```swift
let map = Map()
map["foo"] = "bar"
print( map.tryGet("foo") ) //Outputs "bar"
print( map.tryGet("zoo") ) //Outputs nil
```

<a name="remove"></a>
#### remove

```swift
remove(key)
```

Removes an element with the specified key from a map, returns `true` 
if an element was found, otherwise - `false`.

<a name="clear"></a>
#### clear
```swift
clear()
```
Removes all elements from a map.

<a name="iter"></a>
#### iter

```swift
iter()
```
Returns an instance of an `Iterator` that can be used to loop through the elements of a map. Each element is represented by a tuple with two values labeled as `"key"` and `"value"`. For example, the following code:

```swift
let map = Map.fromTuple( (x = 1, y = 2) )

for x in map {
    print(x)
}
```

outputs:

```
(key: "x", value: 1)
(key: "y", value: 2)
```
<a name="toTuple"></a>
#### toTuple
```swift
toTuple()
```
Converts map to a tuple.

<a name="static_methods"></a>
### Static methods

<a name="fromTuple"></a>
#### fromTuple

```swift
Map.fromTuple(values)
```

Constructs a new map from a given tuple. If you pass an instance of another type the method would fail.

<a name="cons"></a>
### Constructors

<a name="Map"></a>
#### Map

```swift
Map(values = null) //or Map.Map(values = null)
```

A default constructor, creates a new map. If you pass a tuple as an optional
`values` argument, a map is constructed from this tuple.
