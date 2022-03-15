* [Overview](#overview)
* [Type members](#members)
    * [Operators](#operators)
    * [Methods](#methods)
    * [Static methods](#static_methods)
    * [Constructors](#cons)

<a name="overview"></a>
## Overview

Arrays in Dyalect are dynamic indexed arrays. You can remove and add elements. Data type for an array is called `Array`.

Arrays can be created using a special literal form:

```swift
let arr = [1, 2, "string", true, 42.23]
```

An empty array is created like so:

```swift
let arr = []
```

An array initialized with some default value can be created like so:

```swift
let xs = Array.Empty(5, 0) //evaluates to [0, 0, 0, 0, 0]
let nils = Array.Empty(3) //evaluates to [nil, nil, nil]
```

Arrays as well as tuples support indexing, however only indices of type `Integer` are allowed:

```swift
let arr = ['a'..'d'] //evaluates to ['a', 'b', 'c', 'd']

let x = arr[0]
let y = arr[1]
```

Arrays support negative indices, e.g.:

```swift
let xs = [1,2,3]
let[-1] //returns last element of an array
let[-3] //returns first element of an array
```
It is also possible to obtain a "slice" of an array (see [slice](#slice) method) using range syntax. Slices do not create copies of data but instead return iterators with specified bounds. You can convert these iterators to arrays using `toArray` method.

```swift
let xs = ['a', 'b', 'c', 'd', 'e', 'f']
let slice1 = xs[1..3] //{'b', 'c'}
let slice2 = xs[3..] //{'d', 'e', 'f'}
let slice3 = xs[..2] //{'a', 'b'}
let slice4 = xs[-2..] //{'e', 'f'}
```

<a name="members"></a>
## Type members

<a name="operators"></a>
### Operators

Arrays support the following standard operators:
* `+` (add): concatenates two arrays (or an array and any enumerable sequence)
* `==` (equals)
* `!=` (not equals)
* `!` (not): always returns `false`

A `+` operator can be used to concatenate arrays as well as arrays with other enumerables, e.g.:

```swift
let xs = [1,2,3]
xs + [4,5,6] //equals [1,2,3,4,5,6]
xs + (1,2,3) //equals [1,2,3,1,2,3]
xs + "abc"   //equals [1,2,3,'a','b','c']
```

Bear in mind that arrays are always compared by reference, e.g.:

```swift
let xs = [1,2,3]
let ys = [1,2,3]
xs == ys //evaluates to false
```

<a name="methods"></a>
### Methods

<a name="lit"></a>
#### ToLiteral

```swift
ToLiteral()
```

Converts a given array to a string literal:

```swift
let xs = [1, "true", 'c', false]
//Outputs: [1, "true", 'c', false]
print(xs.ToLiteral())
```

<a name="len"></a>
#### Length

```swift
Length()
```
Calculates the length of an array.

<a name="add"></a>
#### Add

```swift
Add(item)
```
Adds an element to an array.

<a name="insert"></a>
#### Insert

```swift
Insert(index, item)
```
Inserts an element at a given index, throws an "index out of range" exception if an index is out of range.

<a name="addRange"></a>
#### AddRange
```swift
AddRange(items)
```

Adds a range of elements, this method accepts either an `Iterator` or an object that can be transformed into an iterator (e.g. tuples, strings and arrays are welcome here).

#### InsertRange
```swift
InsertRange(index, items)
```

Inserts elements at the specified index. This methods accepts either an `Iterator` or an object that can be transformed into an iterator (e.g. tuples, strings, arrays, etc.).

<a name="remove"></a>
#### Remove

```swift
Remove(item)
```

Removes an element from an array, returns `true` if an element was found, otherwise - `false`.

<a name="removeAt"></a>
#### RemoveAt
```swift
RemoveAt(index)
```
Removes an element at a given index, throws an "index out of range" exception if an index is out of range.

<a name="removeRange"></a>
#### RemoveRange
```swift
RemoveRange(items)
```
Removes a given range of `items` from an array. An `items` argument can be of any type that is convertible to an interator, e.g.:

```swift
let xs = [1..10]
func filter() {
    for x in xs when x % 2 == 0 {
        yield x
    }
}
xs.RemoveRange(filter())
//Now xs == [1,3,5,7,9]
```

<a name="removeRangeAt"></a>
#### RemoveRangeAt
```swift
RemoveRangeAt(start, len = nil)
```
Removes a range of elements from the given array starting from index `start`. A number of elements is controller by a `len` argument; if this argument is not provided than length is calculated automatically using formula: `arr.len - start`.

```swift
let xs = [1..10]
xs.RemoveRangeAt(3)
//Now xs == [1,2,3]
```

<a name="removeAll"></a>
#### RemoveAll
```swift
RemoveAll(predicate)
```
Removes all the elements that match the conditions defined by the specified predicate.

```swift
let xs = [1..10]
xs.RemoveAll(x => x % 2 == 0)
//Now xs == [1,3,5,7,9]
```

<a name="clear"></a>
#### Clear
```swift
Clear()
```
Removes all elements from an array.

<a name="indexOf"></a>
#### IndexOf
```swift
IndexOf(item)
```
Returns an index of the first occurence of a given item or `-1` if an item wasn't found.

<a name="lastIndexOf"></a>
#### LastIndexOf
```swift
LastIndexOf(item)
```
Returns an index of the last occurence of a given item or `-1` if an item wasn't found.

<a name="contains"></a>
#### contains
```swift
Contains(value)
```
Checks if an array contains a specified `value`, returns `true` or `false`.

<a name="iter"></a>
#### Iterate

```swift
Iterate()
```
Returns an instance of an `Iterator` that can be used to loop through the elements of an array.

<a name="indices"></a>
#### Indices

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
#### Sort
```swift
Sort(by = nil)
```
Sorts an array in place. A `by` is a function that accepts two elements and returns an integer, e.g.:
```swift
let arr = [4,6,1,3,2,5]
arr.Sort((x,y) => x - y) //arr is [1,2,3,4,5,6]
```
If `by` is not provided, a default sorting algorithm is used (it assumes that values in array implement operators `==`, `!=`, `>` and `<`).

<a name="slice"></a>
#### Slice

```swift
Slice(start = 0, len = nil)
```
Returns an iterator with a "slice" of an array starting from an index `start` with a length `len`. If a `len` parameter is not provided the length is calculated automatically as `array.len() - start`.

<a name="compact"></a>
#### Compact

```swift
Compact()
```
Removes all `nil`-s from an array. An array is modified in-place.

<a name="reverse"></a>
#### Reverse

```swift
Reverse()
```
Reverses the sequence of elements. An array is modified in-place.

<a name="swap"></a>
#### Swap
```swift
Swap(fst, snd)
```
Swaps values of two elements in an array. Elements are identified by
their indices (`fst` and `snd` respectively):

```swift
let xs = [1,2,3]
xs.Swap(1, 3)
print(xs) //Outputs: [1,3,2]
```

<a name="static_methods"></a>
### Static methods

<a name="ssort"></a>
#### Sort
```swift
Array.Sort(values, by = nil)
```

A static equivalent of an instance [sort](#sort) method.

<a name="empty"></a>
#### Rmpty

```swift
Array.Rmpty(size, default = nil)
```
Creates an array of the specified `size` filled with default values. If a `default` value is a function than this function gets evaluated for every element in the array, e.g.:
```swift
func defaultValue() {
    var i = 0
    while true {
        yield i
        i += 1
    }
}
Array.Empty(10, defaultValue())
```
evaluates to `[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]`.

<a name="concat"></a>
#### Concat
```swift
Array.Concat(values...)
```
Concatenates several arrays (or sequences of other type) into a single array:
```swift
//evaluates to [1, 2, 3, 'a', 'b', 'c']
Array.Concat([1,2,3], "abc") 
```

<a name="copy"></a>
#### Copy
```swift
Array.Copy(from, fromIndex = 0, to = nil, toIndex = 0, count)
```
Copies elements from the source array (`from`) to the destination array (`to`). `fromIndex` (by default `0`) determines from which index in the source array the copying starts. `toIndex` (by default `0`) determines the start index in the destination array. `count` determines the total number of elements. It is possible to omit a destination array `to`, in such a case a destination array is generated automatically. Thus the shortest form for this method is:
```swift
let xs = [1, 2, 3, 4, 5]
let ys = Array.Copy(xs, count: 3) //Evaluates to [1, 2, 3]
```
This method modifies a destination array in-place and also yields it as a return value.

<a name="cons"></a>
### Constructors

<a name="Array"></a>
#### Array

```swift
Array(values...) //or Array.Array(values...)
```

A default constructor, creates a new array. The call to this constructor is generated by a compiler when it processes an array literal, e.g. `Array(1, 2, 3)` is an absolute equivalent to `[1, 2, 3]`.
