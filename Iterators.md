* [Overview](#overview)
* [Early exit](#return)
* [Nested iterators](#nested)
* [Type members](#members)
    * [Operators](#operators)
    * [Methods](#methods)
    * [Static methods](#static_methods)
    * [Constructors](#cons)

<a name="overview"></a>
## Overview

Iterators in Dy (represented by an `Iterator` data type) are used to represent collections or sequential calculations. An interesting property of iterators is that they are executed in a non-strict manner. One can also call it lazy evaluation - an expression in iterator is evaluated only when its value is actually needed.

Iterators are created using the following literal form:

```swift
let seq = yields { 1, 2, 3, 4, 5 }
```

You can also create an iterator with just a single element:

```swift
let seq = yields { "foo" }
```

In fact `seq` in the code samples above is not really an iterator, but a function that returns an iterator. Iterator itself is a stateful entity - it can be described as a function that can be called several times and continue its execution from the previous point. For example, on the first call it yields `1`, on the second call it yields `2`, etc.

This is how you can use an iterator:

```swift
for x in seq {
    print(x)
}
```

In the example above `x` will be equal to `1`, `y` to `2` and `z` to `3`. In fact a literal form of an iterator is no more than a syntax sugar for the following definition:

```swift
func createSeq() {
    yield 1
    yield 2
    yield 3
    yield 4
    yield 5
}
let seq = createSeq()
```

(Sometimes you might find that it is more convinient to use shorthand form, sometimes you might prefer the latter version).

The definition above looks like a regular function which returns values several times by using a `yield` keyword instead of `return`. Actually `return` is forbidden in iterator, using it would result in a compilation error. 

Let's take a deeper look at the iterators:

```swift
func myIterator(x, y, z) {
    print("Preparing \(nameof(x))")
    yield x
    print("Now let's take a look at \(nameof(y))")
    yield y
    print("Last but not least - \(nameof(z))")
    yield z
}

let it = myIterator(7, 13, 42)

let x = it.element(at: 0) //Outputs "Preparing x" and returns 7
let y = it.element(at: 1) //Outputs "Now let's take a look at y" and returns 13
let z = it.element(at: 2) //Outputs "Last but not least - z" and returns 42
```

We called iterator three times, it memorized where it left and resumed execution. Function state (changes to local variables) is also preserved:

```swift
func myIterator(x, y, z) {
    x += y 
    yield (x, y, z)
    y -= z
    yield (x, y, z)
    z *= x
    yield (x, y, z)
}

let it = myIterator(7, 13, 42)
let x = it.element(at: 0) //Returns (x: 20, y: 13, z: 42)
let y = it.element(at: 1) //Returns (x: 20, y: -29, z: 42)
let z = it.element(at: 2) //Returns (x: 20, y: -29, z: 840)
```

Of course it is not always convenient to invoke iterators like regular functions. In most cases you can use `for` loop for that:

```swift
for x in myIterator(7, 13, 42) {
    print(x)
}
```

The code above would output:

```
(x: 20, y: 13, z: 42)
(x: 20, y: -29, z: 42)
(x: 20, y: -29, z: 840)
```

<a name="return"></a>
## Early exit
As I already mentioned, it is an error to use a regular `return` statement inside iterators. If you want to break an execution of an iterator (so that it wouldn't be resumed later), you can use a special `yield break` statement:

```swift
func seq() {
    var x = 100
    while x > 0 {
        yield x
        x -= 1
        if x == 87 {
            yield break
        }
    }
    print ("Never")
}

for x in seq() {
    print(x)
}
```

In the example above a user would never see a line `"Never"`. It is not possible to return a value using `yield break`, so you should use regular `yield` right before it:

```swift
yield last_value
yield break
```

To put it simple: `yield` returns a value, and an iterator is ready to be resumed, while `yield break` doesn't return a value, and an iterator is completely terminated.

<a name="nested"></a>
## Nested iterators
Iterators in Dy can be nested. Nesting is supported through the special `yield many` statement:

```swift
func bar() {
    yield 2
    yield 3
}

func foo() {
    yield 1
    yield bar()
}

foo().toArray() //[1,[2,3]]
```

The code above would evaluate to an array `[1,[2,3]]`. However if you alter it like so:

```swift
func bar() {
    yield 2
    yield 3
}

func foo() {
    yield 1
    yield many bar()
}

foo().toArray() //[1,2,3]
```

it would generate a flat `[1,2,3]` array.

<a name="members"></a>
## Type members

<a name="operators"></a>
### Operators

Iterators support the following standard operators:
* `==` (equals)
* `!=` (not equals)
* `!` (not): always return `false`

<a name="methods"></a>
### Methods

<a name="len"></a>
#### len

```swift
len()
```
Calculates a number of elements in an iterator. This method evaluates an iterator.

<a name="count"></a>
#### count
```swift
count(by)
```

Counts all elements in the sequence that satisfies the given predicate:

```swift
let xs = yields {3,5,1,6,2,4}
xs.count(x => x % 2 == 0) //Returns: 3
```

<a name="slice"></a>
#### slice

```swift
slice(start = 0, len = nil)
```
Returns an iterator with a "slice" of this iterator starting from an index `start` with a length `len`. If a `len` parameter is not provided the length is calculated automatically as `array.len() - start`. You can also do slicing with the range syntax, like with other types, e.g. `xs[1..3]`. However, you should bear in mind that slicing might cause the whole iterator to be evaluated. For example, a slice `xs[-1..]` which returns the last element would evaluate the whole iterator.

<a name="reduce"></a>
#### reduce
```swift
reduce(init = 0, by)
```

Reduces a sequence into a single value by applying a `by` lambda to all of its elements. An `init` parameter is used as an initial accumulating value. A `by` value has the following signature: `(Any, Any) => Any`. It takes two values and reduces them to one. E.g. this is how `sum` can be implemented using `reduce`:

```swift
let xs = yields { 1..10 }
let res = xs.reduce(init: 0, by: (x, y) => x + y)
print(res) //Prints: 55
```

<a name="take"></a>
#### take
```swift
take(count)
```

Returns a specified number of elements from the start of a sequence. This function generates a new sequence.

<a name="takeWhile"></a>
#### takeWhile
```swift
takeWhile(predicate)
```

Take elements from a sequence while a condition `predicate` is met. A `predicate` lambda has a signature `Any => Boolean`. Generates a new sequence.

<a name="skip"></a>
#### skip
```swift
skip(count)
```

Bypasses a specified number of elements and then returns a sequence with the remaining elements. This function generates a new sequence.

<a name="skipWhile"></a>
#### skipWhile
```swift
skipWhile(predicate)
```

Skips elements in a sequence while a condition `predicate` is met. A `predicate` lambda has a signature `Any => Boolean`. Generates a new sequence.

<a name="first"></a>
#### first
```swift
first()
```

Returns a first element from a sequence.

<a name="last"></a>
#### last
```swift
last()
```

Returns a last element from a sequence.

<a name="element"></a>
#### element
```swift
element(at)
```

Returns an element `at` a given index.

<a name="reverse"></a>
#### reverse
```swift
reverse()
```

Reverses an iterator, so that a sequence `{1, 2, 3}` becomes `{3, 2, 1}`.

<a name="sort"></a>
#### sort
```swift
sort(by = nil)
```

Returns a new sorted sequence. A `by` is a function that accepts two elements and returns an integer: `(Any, Any) => Integer`.
```swift
var seq = yields { 4,6,1,3,2,5 }
seq = seq.sort((x,y) => x - y) //seq is {1,2,3,4,5,6}
```
If `by` is not provided, a default sorting algorithm is used (it assumes that values in array implement operators `==`, `!=`, `>` and `<`).

<a name="shuffle"></a>
#### shuffle
```swift
shuffle()
```

Returns a new sequence shuffled using a random number generator.

<a name="map"></a>
#### map
```swift
map(transform)
```

Loops over a sequence an applies a `transform` function to every elements of this sequence. A `transform` lambda has the following signature: `Any => Any`, it takes a single value and returns any transformed value. This function generates a new sequence.

<a name="filter"></a>
#### filter
```swift
filter(predicate)
```

Loop over a sequence and return only those elements that match a provided `predicate` condition. An `predicate` lambda has the following signature: `Any => Boolean`, it takes a single value and returns a boolean, indicating whether or not this value should be included in a resulting sequence. This function generates a new sequence.

<a name="any"></a>
#### any
```swift
any(predicate)
```

Tests if at least one element of a sequence satisfies a given `predicate`.

<a name="all"></a>
#### all
```swift
all(predicate)
```
Tests if all elements of a sequence satisfies a given `predicate`.

<a name="contains"></a>
#### contains
```swift
contains(value)
```
Checks if a sequence contains a specified `value`, returns `true` or `false`.

<a name="toArray"></a>
#### toArray

```swift
toArray()
```
Converts an iterator to an array.

<a name="toTuple"></a>
#### toTuple

```swift
toTuple()
```
Converts an iterator to a tuple.

<a name="toDictionary"></a>
#### toDictionary

```swift
toDictionary(key, value = nil)
```

Converts an iterator to a [dictionary](#Dictionary), using provided key and value selectors. Both `key` and `value` have the following signature: `Any => Any`. They accept an element of a sequence and returns a part of this element which should be used either as a key or as a value. `value` is optional, if it is not provided than the whole element is used as a value.

```swift
let xs = yields {
    (key: 1, value: "Foo"),
    (key: 2, value: "Bar"),
    (key: 3, value: "Zoo")
}
var map = xs.toDictionary(selectKey: kv => kv::key, selectValue: kv => kv::value)
for (key, value) in map {
    print("\(key)=\(value)")
}
```

Outputs:

```
1=Foo
2=Bar
3=Zoo
```

<a name="static_methods"></a>
### Static methods

Iterators support the following static methods:

<a name="concat"></a>
#### concat 

```swift
Iterator.concat(values...)
```
Combines several iterators (or instances of any objects that can be converted into an iterator) to a single iterator, e.g.:

```swift
var it = Iterator.concat(yields {1,2,3}, yields {4,5,6})
it //Evaluates to {1,2,3,4,5,6}
```

<a name="range"></a>
#### range
```swift
Iterator.range(from = 0, to = nil, by = 1)
```

Creates a range of values. If you don't specify `to` an infinite range is created. For more details please refer to the article about [ranges](Ranges).

<a name="empty"></a>
#### empty
```swift
Iterator.empty()
```

Creates an empty iterator.

<a name="repeat"></a>
#### repeat
```swift
Iterator.repeat(value)
```

Creates an infinite iterator by repeating a given `value`. If this value is a function than it gets evaluated for every element of a resulting sequence.

<a name="cons"></a>
### Constructors

<a name="Iterator"></a>
#### Iterator

```swift
Iterator(values...) //or Iterator.Iterator(value)
```
A default constructor, creates a new instance of an iterator. This constructor is equivalent to a static `concat` method.

