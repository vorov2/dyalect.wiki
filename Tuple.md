* [Overview](#overview)
* [Operators](#operators)
* [Methods](#methods) 
* [Static methods](#statics)

<a name="overview"></a>
# Overview

Tuples are indexed arrays with a fixed size. You can't remove or add elements. Tuples are useful if you want to quickly tie up several values together, e.g. to return several values from a function and so on.

The data type name is `Tuple`.

```swift
let numbers = (1, 2, 3.4)
let misc = ("Hello", 42, true, 'Yes', 'No', 3.14)
```

You can also create a tuple with just a single element using a traling comma like so:

```swift
let xx = (42,)
```

Every element in tuple can have an optional label:

```swift
let point = (x: 14, y: 34)
let person = (name: "John", age: 18, gender: "Male")
```

An element of a tuple can be accessed through an indexer - either by index or by name:

```swift
let name = person["name"]
let age = person[1]
```

However be careful - if your index is out of range a runtime exception would be thrown. You can calculate the number of elements in tuple using `Length` method:

```swift
if person.Length() >= 3 {
    var thirdElement = person[2]
    //something else
}
```

It is also possible to access named elements of a tuple using a member access syntax, e.g.:

```swift
let name = person.name
let age = person.age
```

Tuples support negative indices, e.g.:

```swift
let xs = (1,2,3)
xs[-1] //returns last element
xs[-3] //returns first element
```

Last, but not least it is possible to obtain a slice of a tuple (see [Slice](#slice) method) using range syntax. Slices do not create copies of data but instead return iterators with specified bounds. You can convert these iterators to tuples using `ToTuple` method.

```swift
let xs = ('a', 'b', 'c', 'd', 'e', 'f')
let slice1 = xs[1..3] //{'b', 'c'}
let slice2 = xs[3..] //{'d', 'e', 'f'}
let slice3 = xs[..2] //{'a', 'b'}
let slice4 = xs[-2..] //{'e', 'f'}
```

All elements in tuples are read-only by default. If you try to redefine an element of a tuple, a `IndexReadOnly` exception would be generates:

```swift
let xs = (x: 12, y: 24)
xs.x = 6 //throws FieldReadOnly
```

If this is not a desired behavior you can declare certain tuple elements as mutable using `var` keyword:

```swift
//x is mutable, but y is not
let xs = (var x: 12, y: 24)
xs.x = 6 //Works fine
xs.y = 12 //throws FieldReadOnly
```

This type supports the following mixins: [`Sequence`](Mixins#sequence), [`Collection`](Mixins#collection), [`Container`](Mixins#container), [`Show`](Mixins#show), [`Equatable`](Mixins#equatable), [`Order`](Mixins#order).

<a name="operators"></a>
# Operators

Tuples support the following standard operators:
* `+` (add): concatenates two tuples (or a tuple and any enumerable sequence)
* `==` (equals)
* `!=` (not equals)
* `>` (greater)
* `<` (lesser)
* `!` (not): always return `false`
* `[]` (indexing): indexing operator can be used to both obtain and set individual elements
* `as` (casting): supports casting to `Array`, `Set` and `Iterator`
* `in` (contains): check if a key is present in tuple, only accepts strings

A `+` operator can be used to concatenate tuples as well as tuples with other enumerables, e.g.:

```swift
let xs = (1,2,3)
xs + (4,5,6) //equals (1,2,3,4,5,6)
xs + [1,2,3] //equals (1,2,3,1,2,3)
xs + "abc"   //equals (1,2,3,'a','b','c')
```

Unlike arrays tuples support structural equality. It means that instances of tuples are compared element by element:

```swift
let t1 = (1, 2, 3)
let t2 = (1, 2, 3)
t1 == t2 //evaluates to true
```

When comparing tuples the comparison would walk through the elements of both tuples until one of them would run out of elements. In other words, comparison of tuples `(1, 2)` and `(3, 4, 5)` would have the same result as comparison of tuples `(1, 2)` and `(3, 4)`.

Tuples are compared until at least one element meets the condition (beign lesser or greater than other element):

```swift
(0, 1) < (1, 0) //true
(1, 2, 3, 99) > (1, 2, 3, 98, 1024) //true
(1, 2, 2, 1024) > (1, 2, 3, 1) //false
```

<a name="methods"></a>
# Methods 

<a name="clone"></a>
## Clone

```swift
Clone()
```

For an immutable tuple works as an identity function - returns the same instance of a tuple. For a tuple with mutable fields returns a shallow copy. See article about [`Object`](Object#clone) for more details.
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

```swift
let xs = (1, "true", 'c', false)
//Outputs: (1, "true", 'c', false)
print(xs.ToString())
```

<a name="len"></a>
## Length

```swift
Length()
```
Calculates the length of a tuple.

<a name="add"></a>
## Add

```swift
Add(value)
```

Adds an element to the end of a given tuple and a returns a new tuple. 

_This method doesn't change a tuple in-place but instead creates a new tuple:_

```swift
let xs = (1,2,3)
xs = xs.Add(4)
xs //equals to (1,2,3,4)
```


<a name="removeField"></a>
## RemoveField

```swift
RemoveField(field)
```

Removes a given field from a tuple.

_This method doesn't change a tuple in-place but instead creates a new tuple:_

```swift
let xs = (x: 1, y: 2, z: 3)
xs = xs.RemoveField("y")
xs //equals to (x: 1, z: 3)
```

<a name="remove"></a>
## Remove

```swift
Remove(value)
```

Removes a given element from a tuple.

_This method doesn't change a tuple in-place but instead creates a new tuple:_

```swift
let xs = (1,2,3)
xs = xs.Remove(2)
xs //equals to (1,3)
```

<a name="removeAt"></a>
## RemoveAt

```swift
RemoveAt(index)
```

Removes an element with a given index from a tuple.

_This method doesn't change a tuple in-place but instead creates a new tuple:_

```swift
let xs = (1,2,3)
xs = xs.RemoveAt(1)
xs //equals to (1,3)
```

<a name="slice"></a>
## Slice

```swift
Slice(index = 0, count = nil)
```
Returns an iterator with a slice of a tuple starting from a given `index` with a length specified by `count`. If a `count` parameter is not provided the length is calculated automatically as `[tuple].Length() - index`.

<a name="keys"></a>
## Keys

```swift
Keys()
```
Returns all the keys (or labels) in a tuple if any, e.g.:
```swift
var point = (x: 1, 2, z: 3)
for x in point.Keys() {
    print(x, terminator: " ")
}
```
outputs: `x z`.

<a name="sort"></a>
## Sort

```swift
Sort(comparer = nil)
```

Sorts all elements in a tuple and returns a new instance of a tuple. A `comparer` is a function that accepts two elements and returns an integer, e.g.:

```swift
var xs = (4,6,1,3,2,5)
var ys = xs.Sort((x,y) => x - y) //ys is [1,2,3,4,5,6]
```

If `comparer` is not provided, a default sorting algorithm is used (it assumes that values in a tuple implement operators `==`, `!=`, `>` and `<`.

Tuples support sorting for both regular and tagged values, e.g.:

```swift
var xs = (y: 2, x: 1)
var ys = xs.Sort((x,y) => x - y) //ys is (x: 1, y: 2)
```

<a name="contains"></a>
## ContainsField
```swift
ContainsField(key)
```

Checks if a tuple contains a specified `field`. Similar to `in` operator.

<a name="iter"></a>
## Iterate

```swift
Iterate()
```
Returns an instance of an `Iterator`, that can be used to loop through the elements of a tuple.

<a name="indices"></a>
## Indices

```swift
Indices()
```

Returns indices of all the elements in a tuple, e.g.:

```swift
var pair = (1,2)
for x in pair.Indices() {
    print(x)
}
```

outputs `0 1`.

<a name="fst"></a>
## First

```swift
First()
```

Returns a first element of a tuple.

<a name="snd"></a>
## Second

```swift
Second()
```

Returns a second element of a tuple.

<a name="compact"></a>
## Compact
```swift
Compact(predicate = nil)
```

Compacts a tuple. If `predicate` is not provided than all `nil` values are removed from tuple. If `predicate` is provided it is applied to each value in a tuple; if is returns `true` than this value is removed. 

`Compact` method always creates a new tuple:

```swift
let xs = (1, 2, nil, 3)
let ys = xs.Compact()
print(xs) //Outputs: "(1, 2, nil, 3)"
print(ys) //Outputs: "(1, 2, 3)"
```

<a name="alter"></a>
## Alter
```swift
Alter(values...)
```
Constructs a new tuple based on the current instance. All tuple fields are inherited unless you explicitly override them in a new tuple. If an element in a new tuple is a positional element it is always added to the end of the newly constructed tuple.

Normally this method would be used to change or add fields to an immutable tuple:

```swift
let xs = (x: 1, y: 2)
let ys = xs.Alter(y: 22, z: 3) //or xs.Alter(values: (y: 22, z: 3))
print(ys) //Outputs: (x: 1, y: 22, z: 3)
```

<a name="toArray"></a>
## ToArray
```swift
ToArray()
```
Converts a given tuple to an array.


<a name="toDictionary"></a>
## ToDictionary
```swift
ToDictionary()
```
Converts a given tuple to a dictionary.

<a name="toSet"></a>
## ToSet
```swift
ToSet()
```

Converts a tuple to [`Set`](Set).

<a name="statics"></a>
# Static methods

<a name="Tuple"></a>
## Tuple

```swift
Tuple(values...) //or Tuple.Tuple(values...)
```

A default constructor, creates a tuple with any number of elements, e.g.:

```swift
Tuple(1, 2, 3, "foo", "bar", 4, 5, 6)
```

<a name="pair"></a>
## Pair

```swift
Tuple.Pair(first, second)
```

Creates a tuple with two elements.

<a name="triple"></a>
## Triple

```swift
Tuple.Triple(first, second, third)
```

Creates a tuple with three elements.

<a name="ssort"></a>
## Sort
```swift
Tuple.Sort(tuple, comparer = nil)
```

A static equivalent of an instance [Sort](#sort) method.

<a name="concat"></a>
## Concat

```swift
Tuple.Concat(values...)
```

Concatenates several tuples (or enumerables of other type) into a single tuple:

```swift
Tuple.Concat((1,2,3), "abc") //evaluates to (1, 2, 3, 'a', 'b', 'c')
```
