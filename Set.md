* [Overview](#overview)
* [Operators](#operators)
* [Methods](#methods)
* [Static methods](#statics)

<a name="overview"></a>
# Overview

Set represents a collection of uniquie values. You can create set using a constructor like so:

```swift
let xs = Set() //An empty set
let ys = Set(1, 2, 3) //Initialized with initial values
```

Set doesn't support indexing however you can add and remove elements:

```swift
let xs = Set()
xs.Add(1)
xs.Add(2)
xs.Add(2)
print(xs.Length()) //Outputs: 2
```

All elements in a set are unique. If you try to add an already existing element a set doesn't throw an exception (like `Dictionary`), it simply terminates an operation and returns `false`:

```swift
print()
let xs = Set(1, 2, 3)
print( xs.Add(1) ) //Prints: false
```

This type supports the following mixins: [`Sequence`](Mixins#sequence), [`Lookup`](Mixins#lookup),  [`Show`](Mixins#show), [`Equatable`](Mixins#equatable).

<a name="operators"></a>
# Operators

Sets support the following standard operators:
* `==` (equals)
* `!=` (not equals)
* `!` (not): always returns `false`
* `[]` (indexing): indexing operator can be used to both obtain and set individual elements
* `as` (casting): supports casting to `Array` and `Tuple`

Sets are always compared by value, e.g.:

```swift
let xs = Set(1, 2, 3)
let ys = Set(1, 2, 3)
xs == ys //evaluates to true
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
Calculates the number of elements in the set.

<a name="add"></a>
## Add

```swift
Add(value)
```

Adds a given `value` to a set. Returns `true` if a `value` was successfully added, `false` if is already present.

<a name="remove"></a>
## Remove

```swift
Remove(value)
```

Removes a given `value` to a set. Returns `true` if a `value` was successfully removed, `false` if is not present in a set.

<a name="clear"></a>
## Clear

```swift
Clear()
```
Removes all elements from a set.

<a name="contains"></a>
## Contains

```swift
Contains(value)
```

Return `true` if a set contains a `value`, otherwise - `false`.

<a name="except"></a>
## ExceptOf

```swift
ExceptOf(other)
```

Removes all elements from the specified sequence (any type convertible to an iterator) from the current set.

<a name="intersect"></a>
## IntersectWith

```swift
IntersectWith(other)
```

Modifies the current set to contain only elements that are present in itself and in the specified sequence (any type convertible to an iterator).

<a name="union"></a>
## UnionWith

```swift
UnionWith(other)
```

Modifies the current set to contain all elements that are present in itself, the specified sequence (any type convertible to an iterator), or both.

<a name="overlaps"></a>
## OverlapsWith

```swift
OverlapsWith(other)
```

Determines whether the current set and a specified sequence (any type convertible to an iterator) share common elements. Returns `true` of `false`.

<a name="isSubset"></a>
## IsSubsetOf

```swift
IsSubsetOf(other)
```

Determines whether the current set is a subset of the specified sequence (any type convertible to an iterator). Returns `true` of `false`.

<a name="isSuperset"></a>
## IsSupersetOf

```swift
IsSupersetOf(other)
```

Determines whether the current set is a superset of the specified sequence (any type convertible to an iterator). Returns `true` of `false`.

<a name="iter"></a>
## Iterate

```swift
Iterate()
```
Returns an instance of an `Iterator` that can be used to loop through the elements of a set.

<a name="toTuple"></a>
## ToTuple

```swift
ToTuple()
```
Converts a set to a tuple.

<a name="toArray"></a>
## ToArray

```swift
ToArray()
```

Converts a set to an array.

<a name="statics"></a>
# Static methods


<a name="Set"></a>
## Set

```swift
Set(values...) //or Set.Set(values...)
```

A default constructor, creates a new set. It accepts an optional list of values that would be used to construct a set:

```swift
let xs = Set(1, 2, 3)
print(xs) //prints: Set (1, 2, 3)
```