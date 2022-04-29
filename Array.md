* [Overview](#overview)
* [Operators](#operators)
* [Methods](#methods)
* [Static methods](#static_methods)

<a name="overview"></a>
# Overview

Arrays in Dyalect are dynamic indexed arrays. You can remove and add elements to a dynamic array. Data type for an array is called `Array`.

Arrays can be created using a special literal form:

```swift
let arr = [1, 2, "string", true, 42.23]
```

An empty array is created like so:

```swift
let arr = []
```

An array initialized with default values can be created using a static [`Empty`](#empty) method:

```swift
let xs = Array.Empty(3, 0) //evaluates to [0, 0, 0]
let nils = Array.Empty(3) //evaluates to [nil, nil, nil]
```

Arrays as well as tuples support indexing, however only indices of type [`Integer`](Integer) are allowed:

```swift
let arr = ['a'..'d'] //evaluates to ['a', 'b', 'c', 'd']

let x = arr[0]
let y = arr[1]
```

Arrays support negative indices, e.g.:

```swift
let xs = [1,2,3]
xs[-1] //returns last element of an array
xs[-3] //returns first element of an array
```
It is also possible to obtain a slice of an array (see [`Slice`](#slice) method) using range syntax. Slices do not create copies of data but instead return iterators with the specified bounds. You can convert an interator to an array using built-in [`ToArray`](#toArray).

```swift
let xs = ['a', 'b', 'c', 'd', 'e', 'f']
let slice1 = xs[1..3] //{'b', 'c'}
let slice2 = xs[3..] //{'d', 'e', 'f'}
let slice3 = xs[..2] //{'a', 'b'}
let slice4 = xs[-2..] //{'e', 'f'}
let ys = slice4.ToArray() //evaluated to an array
```

Arrays implement a [`Collection` mixin](Mixins#collection) with defines read-only indexer and `Length`.

<a name="operators"></a>
# Operators

Arrays support the following standard operators:
* `+` (add): concatenates two arrays (or an array and any enumerable sequence)
* `==` (equals): uses reference comparison
* `!=` (not equals): uses reference comparison
* `!` (not): always returns `false`
* `[]` (indexing): indexing operator can be used to both obtain and set individual elements
* `as` (casting): supports casting to `Tuple`, `Iterator` and `Set`. 
* `in` (contains): check if an element is present in an array

A `+` operator can be used to concatenate arrays, e.g.:

```swift
let xs = [1,2,3]
xs + [4,5,6] //[1,2,3,4,5,6]
xs + (1,2,3) //1,2,3,1,2,3]
xs + "abc"   //[1,2,3,'a','b','c']
```

If a right operand is not an array, but another iteratable entity (e.g. a tuple, a string, a set), it gets automatically converted to an array:

```swift
let xs = ['f', 'o', 'o'] + "bar"
xs //evaluates to ['f', 'o', 'o', 'b', 'a', 'r']
```

Also bear in mind that arrays are always compared by reference, e.g.:

```swift
let xs = [1,2,3]
let ys = [1,2,3]
xs == ys //false
```

If you need a structural comparison you can consider using [tuples](Tuple). You can also use [pattern matching](Pattern-matching) to inspect elements of an array instead of an equals operator:

```swift
let xs = [1,2,3]

if (xs == [1,2,3]) { //false because reference comparison
    print("xs == [1,2,3]")
} else if xs is [1,2,3] { //true because pattern matching
    print("xs is [1,2,3]")
}
```

The program above would output `"xs is [1,2,3]"`.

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
Returns a string representation of an array:

```swift
let xs = [1, "true", 'c', false]

print(xs.ToString())
//Outputs: [1, true, c, false]
```

<a name="clone"></a>
## Clone
```swift
Clone()
```
Creates a new array with the same set of elements.

```swift
let xs = [1,2,3]
print(xs == xs) //true
print(xs == xs.Clone()) //false
```

<a name="toLiteral"></a>
## ToLiteral
```swift
ToLiteral()
```

Converts a given array to a string literal:

```swift
let xs = [1, "true", 'c', false]

print(xs.ToLiteral())
//Outputs: [1, "true", 'c', false]
```

<a name="len"></a>
## Length
```swift
Length()
```
Calculates the length of an array.

<a name="add"></a>
## Add
```swift
Add(value)
```
Adds an element to an array.

<a name="insert"></a>
## Insert
```swift
Insert(index, value)
```
Inserts an element at a given `index`, throws `@IndexOutOfRange` exception if an index is out of range.

<a name="addRange"></a>
## AddRange
```swift
AddRange(values)
```

Adds a range of elements to an array. This method accepts any iteratable objects (e.g. tuples, strings and arrays are welcome here).

<a name="insertRange"></a>
## InsertRange
```swift
InsertRange(index, values)
```

Inserts elements at the specified index. This method accepts any iteratable objects (e.g. tuples, strings and arrays are welcome here).

<a name="remove"></a>
## Remove

```swift
Remove(value)
```

Removes an element from an array, returns `true` if an element was found, otherwise - `false`.

<a name="removeAt"></a>
## RemoveAt
```swift
RemoveAt(index)
```
Removes an element at a given index, throws `@IndexOutOfRange` exception if an index is out of range.

<a name="removeRange"></a>
## RemoveRange
```swift
RemoveRange(values)
```
Removes a given range of `values` from an array. Argument `values` can be of any type that is convertible to an interator, e.g.:

```swift
let xs = [1..10]
func filter() {
    for x in xs when x % 2 == 0 {
        yield x
    }
}

xs.RemoveRange(filter())
//xs is [1,3,5,7,9]
```

<a name="removeRangeAt"></a>
## RemoveRangeAt
```swift
RemoveRangeAt(index, count = nil)
```
Removes a range of elements from the given array starting from a given `index`. A number of elements is controlled by a `count` argument. If this argument is not provided than length is calculated automatically as `[array].Length() - index`.

```swift
let xs = [1..10]
xs.RemoveRangeAt(3)
//xs is [1,2,3]
```

<a name="removeAll"></a>
## RemoveAll
```swift
RemoveAll(predicate)
```
Removes all the elements that match the condition defined by the specified `predicate`.

```swift
let xs = [1..10]
xs.RemoveAll(x => x % 2 == 0)
//xs is [1,3,5,7,9]
```

<a name="clear"></a>
## Clear
```swift
Clear()
```
Removes all elements from an array.

<a name="indexOf"></a>
## IndexOf
```swift
IndexOf(value)
```
Returns an index of the first occurence of a given item or `-1` if an item wasn't found.

<a name="lastIndexOf"></a>
## LastIndexOf
```swift
LastIndexOf(value)
```
Returns an index of the last occurence of a given item or `-1` if an item wasn't found.

<a name="contains"></a>
## Contains
```swift
Contains(value)
```
Checks if an array contains a specified `value`, returns `true` or `false`. This method is called when you use `in` operator.

<a name="iter"></a>
## Iterate
```swift
Iterate()
```
Returns an instance of an `Iterator` that can be used to loop through the elements of an array.

<a name="indices"></a>
## Indices
```swift
Indices()
```
Returns an iterator with all indices in the array, e.g. the code:
```swift
let xs = [1,2,3,4,5]
for x in xs.Indices() {
    print(x, terminator: " ")
}
```
outputs `0 1 2 3 4`.

<a name="sort"></a>
## Sort
```swift
Sort(comparer = nil)
```
Sorts an array in-place. A `comparer` is a function that accepts two elements and returns an integer, e.g.:
```swift
let arr = [4,6,1,3,2,5]
arr.Sort((x,y) => x - y) //arr is [1,2,3,4,5,6]
```
If `comparer` is not provided, a default sorting algorithm is used (it assumes that values in array implement operators `==`, `!=`, `>` and `<`).

This method returns `nil`, an array is always modified in-place.

<a name="slice"></a>
## Slice
```swift
Slice(index = 0, count = nil)
```
Returns an iterator with a slice of an array starting from a given `index` with a length specified by `count`. If a `count` parameter is not provided the length is calculated automatically as `[array].Length() - index`.

<a name="compact"></a>
## Compact
```swift
Compact(predicate = nil)
```

Compacts an array. If `predicate` is not provided than all `nil` values are removed from an array. If `predicate` is provided it is applied to each value in an array; if is returns `true` than this value is removed.

The array is modified in-place, and this method always `nil`:

```swift
let xs = [1, 2, nil, 3]
xs.Compact()
print(xs) //Outputs: "(1, 2, 3)"
```

<a name="reverse"></a>
## Reverse
```swift
Reverse()
```
Reverses an array. This method returns `nil`, an array is always modified in-place.

<a name="swap"></a>
## Swap
```swift
Swap(index, other)
```
Swaps values of two elements in an array. Elements are identified by
their indices:

```swift
let xs = [1,2,3]
xs.Swap(1, 3)
print(xs) //Outputs: [1,3,2]
```

<a name="toSet"></a>
## ToSet
```swift
ToSet()
```

Converts an array to a [`Set`](Set).

<a name="static_methods"></a>
# Static methods

<a name="Array"></a>
## Array
```swift
Array(values...) //or Array.Array(values...)
```

Creates a new array. The call to this method is generated by a compiler when it processes an array literal, e.g. `Array(1, 2, 3)` is an equivalent of `[1, 2, 3]`.

<a name="ssort"></a>
## Sort
```swift
Array.Sort(values, comparer = nil)
```
This method is similar to [Sort](#sort) method, but unlike instance method (which always yields `nil`) it returns a sorted array. Threre is another difference in behavior: if `values` parameter is not an array it tries to convert it to array before sorting. As a result a new instance of an array can be created:

```swift
let xs = [3,2,1]
var res = Array.Sort(xs) == xs 
//res is true, no new instances are created

let ys = (3,2,1)
res = Array.Sort(ys) == ys
//res is false, the result of Array.Sort is not a tuple
//but a new instance of an array
```

<a name="empty"></a>
## Empty
```swift
Array.Empty(count, default = nil)
```
Creates an array of the specified size filled with default values. If a `default` value is a function than this function gets evaluated for every element in the array, e.g.:

```swift
Array.Empty(5, rnd)
//Evaluates to (possible outcome):
//[443394308, 933795901, 66951982, 1636539683, 1058643737]
```

Another example with an [iterator](Iterators):

```swift
func defaultValue() {
    var i = 0
    while true {
        yield i
        i += 1
    }
}

//Iterator is also treated like a function by Array.Empty
var iter = defaultValue()
Array.Empty(10, iter)
//Evaluates to:
//[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```


**Tip**: If you need to generate a range of values it is recommended to use built-in [ranges](Ranges) for better performance and wider set of features.

<a name="concat"></a>
## Concat
```swift
Array.Concat(values...)
```
Concatenates several arrays (or other iteratable sequences) into a single array:
```swift
//evaluates to [1, 2, 3, 'a', 'b', 'c']
Array.Concat([1,2,3], "abc") 
```

This is similar to the `+` operator, however when using a `+` operator a type of a result is determined by a type of a left argument:

```swift
[1, 2, 3] + (4, 5, 6) //The result is an array
(1, 2, 3) + [4, 5, 6] //The result is a tuple
```

When you use `Concat` method the result is always an array:

```swift
Array.Concat([1, 2, 3], (4, 5, 6)) //The result is an array
Array.Concat((1, 2, 3), [4, 5, 6]) //The result is also an array
```

<a name="copy"></a>
## Copy
```swift
Array.Copy(source, index = 0, destination = nil, toIndex = 0, count = nil)
```
Copies elements from the `source` array to the `destination` array. An `index` (by default `0`) determines from where the copying starts and a `destinationIndex` (by default `0`) determines the start index in the destination array. The `count` parameter determines the total number of elements. If `count` is not provided it is assumed to be of the length of the `source` array:

```swift
let xs = [1, 2, 3]
let ys = [0, 0, 0, 0]
Array.Copy(xs, destination: ys, destinationIndex: 1)
print(ys) //Outputs: [0, 1, 2, 3]
```
This method modifies a `destination` array in-place and also returns it as a return value.

It is possible to omit a `destination` array, in such a case a destination array is generated automatically. As a result the shortest form for this method is:

```swift
let xs = [1, 2, 3, 4, 5]
let ys = Array.Copy(xs, count: 3) //Evaluates to [1, 2, 3]
```

