* [Overview](#overview)
* [Operators](#operators)
* [Methods](#methods)
* [Static methods](#static_methods)

<a name="overview"></a>
# Overview

Dictionaries represent a collection of key/value pairs that are organized based on the hash code of the key.

Dictionaries can be created using a constructor, e.g.

```swift
let m1 = Dictionary() //An empty dictionary
let m2 = Dictionary(x: 1, y: 2) //Initialized from a tuple
```

There is also a dictionary literal:

```swift
let xs = [x: 1, y: 2, "long key": 42]
```

Keys in dictionaries can be of any type including [custom types](Custom-types).

Dictionaries support indexing and you can use indexes to obtain and add/assign elements in the following manner:

```swift
let map = Dictionary()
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

This type supports the following mixins: [`Sequence`](Mixins#sequence), [`Collection`](Mixins#collection), [`Container`](Mixins#container), [`Show`](Mixins#show).

<a name="operators"></a>
# Operators

Dictionaries support the following standard operators:
* `==` (equals)
* `!=` (not equals)
* `!` (not): always returns `false`
* `[]` (indexing): indexing operator can be used to both obtain and set individual elements
* `as` (casting): supports casting to `Tuple`
* `in` (contains): check if a key is present in dictionary

During a type conversion to tuple a constructed tuple retains keys as element labels:

```swift
let xs = [x: 1, y: 2]
let ys = xs as Tuple //ys equals to: (x: 1, y: 2)
```

Bear in mind that dictionaries are always compared by reference, e.g.:

```swift
let xs = [x: 1, y: 2]
let ys = [x: 1, y: 2]
xs == ys //evaluates to false
```

<a name="methods"></a>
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
Returns a string representation of this instance.

<a name="len"></a>
## Length

```swift
Length()
```
Calculates the number of elements in the dictionary.

<a name="add"></a>
## Add

```swift
Add(key, value)
```

Adds an element with the specified key and value into the dictionary.

<a name="tryAdd"></a>
## TryAdd

```swift
TryAdd(key, value)
```
Makes an attempt to add an element with the specified key and value into the
dictionary and returns `true` if an element was added or `false` if it wasn't.

<a name="tryGet"></a>
## TryGet

```swift
TryGet(key)
```

Attempts to obtain an element with the specified key and returns its value if
such a key is present in the dictionary, otherwise returns `nil`:

```swift
let map = Dictionary()
map["foo"] = "bar"
print( map.TryGet("foo") ) //Outputs "bar"
print( map.TryGet("zoo") ) //Outputs nil
```

<a name="remove"></a>
## Remove

```swift
Remove(key)
```

Removes an element with the specified key from a dictionary, returns `true` 
if an element was found, otherwise - `false`.

<a name="contains"></a>
## ContainsKey

```swift
ContainsKey(key)
```

Checks if a dictionary contains a specified `key`.

<a name="containsValue"></a>
## ContainsValue
```swift
ContainsValue(value)
```

Checks if a dictionary contains a given `value`.

<a name="compact"></a>
## Compact
```swift
Compact(predicate = nil)
```

Compacts a dictionary. If `predicate` is not provided than all entries with `nil` values are removed from dictionary. If `predicate` is provided it is applied to each value in a dictionary; if is returns `true` than the entry with this value is removed. The dictionary is modified in-place.

<a name="Clear"></a>
## Clear
```swift
Clear()
```
Removes all elements from a dictionary.

<a name="iter"></a>
## Iterate

```swift
Iterate()
```
Returns an instance of an `Iterator` that can be used to loop through the elements of a dictionary. Each element is represented by a tuple with two values labeled as `"key"` and `"value"`. For example, the following code:

```swift
let map = [x = 1, y = 2]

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
## ToTuple

```swift
ToTuple()
```
Converts dictionary to a tuple.

<a name="getAndRemove"></a>
## GetAndRemove

```swift
GetAndRemove(key)
```

Obtains an element with the specified `key` from a dictionary and removes it by performing a single search of this element. Returns a found element or `nil` if nothing was found.

<a name="static_methods"></a>
# Static methods

<a name="Dictionary"></a>
## Dictionary

```swift
Dictionary(values...) //or Dictionary.Dictionary(values...)
```

A default constructor, creates a new dictionary. If you pass a tuple, a dictionary is constructed from this tuple. It is also possible to use a shortcut syntax in this case and to avoid double parens:

```swift
Dictionary (x: 1, y: 2, "long key name": 33)
```

<a name="fromTuple"></a>
## FromTuple

```swift
Dictionary.FromTuple(values)
```

Constructs a new dictionary from a given tuple. If you pass an instance of another type the method would fail. This method is equivalent to a type constructor.

