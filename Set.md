* [Overview](#overview)
* [Type members](#members)
    * [Operators](#operators)
    * [Methods](#methods)
    * [Static methods](#static_methods)
    * [Constructors](#cons)

<a name="overview"></a>
## Overview

Set represents a collection of uniquie values. You can create set using a constructor like so:

```swift
let xs = Set() //An empty set
let ys = Set(1, 2, 3) //Initialized with initial values
```

Set doesn't support indexing however you can add and remove elements:

```swift
let xs = Set()
xs.add(1)
xs.add(2)
xs.add(2)
print(xs.len()) //Outputs: 2
```

All elements in a set are unique. If you try to add an already existing element a set doesn't throw an exception (like Dictionary), it simply terminates an operation and returns `false`:

```swift
print()
let xs = Set(1, 2, 3)
print( xs.add(1) ) //Prints: false
```

<a name="members"></a>
## Type members

<a name="operators"></a>
### Operators

Sets support the following standard operators:
* `==` (equals)
* `!=` (not equals)
* `!` (not): always returns `false`

Sets are always compared by value, e.g.:

```swift
let xs = Set(1, 2, 3)
let ys = Set(1, 2, 3)
xs == ys //evaluates to true
```

<a name="methods"></a>
### Methods

<a name="len"></a>
#### len

```swift
len()
```
Calculates the number of elements in the set.

<a name="add"></a>
#### add

```swift
add(value)
```

Adds a given `value` to a set. Returns `true` if a `value` was successfully added, `false` if is already present.

<a name="remove"></a>
#### remove

```swift
remove(value)
```

Removes a given `value` to a set. Returns `true` if a `value` was successfully removed, `false` if is not present in a set.

<a name="clear"></a>
#### clear
```swift
clear()
```
Removes all elements from a set.

<a name="contains"></a>
#### contains
```swift
contains(value)
```
Return `true` if a set contains a `value`, otherwise - `false`.

<a name="except"></a>
#### except
```swift
except(with)
```
Removes all elements from the specified sequence (any type convertible to an iterator) from the current set.

<a name="intersect"></a>
#### intersect
```swift
intersect(with)
```
Modifies the current set to contain only elements that are present in itself and in the specified sequence (any type convertible to an iterator).

<a name="union"></a>
#### union
```swift
union(with)
```
Modifies the current set to contain all elements that are present in itself, the specified sequence (any type convertible to an iterator), or both.

<a name="overlaps"></a>
#### overlaps
```swift
overlaps(with)
```
Determines whether the current set and a specified sequence (any type convertible to an iterator) share common elements. Returns `true` of `false`.

<a name="isSubset"></a>
#### isSubset
```swift
isSubset(of)
```
Determines whether the current set is a subset of the specified sequence (any type convertible to an iterator). Returns `true` of `false`.

<a name="isSuperset"></a>
#### isSuperset
```swift
isSuperset(of)
```
Determines whether the current set is a superset of the specified sequence (any type convertible to an iterator). Returns `true` of `false`.

<a name="iter"></a>
#### iter

```swift
iter()
```
Returns an instance of an `Iterator` that can be used to loop through the elements of a set.

<a name="toTuple"></a>
#### toTuple
```swift
toTuple()
```
Converts a set to a tuple.

<a name="toArray"></a>
#### toTuple
```swift
toTuple()
```
Converts a set to an array.

<a name="cons"></a>
### Constructors

<a name="Set"></a>
#### Set

```swift
Map(values...) //or Set.Set(values = null)
```

A default constructor, creates a new set. It accepts an optional list of values that would be used to construct a set:

```swift
let xs = Set(1, 2, 3)
print(xs) //prints: Set (1, 2, 3)
```
