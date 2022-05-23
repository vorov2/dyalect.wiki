* [Overview](#overview)
* [Early exit](#return)
* [Nested iterators](#nested)
* [Operators](#operators)
* [Methods](#methods)
* [Static methods](#static_methods)

<a name="overview"></a>
# Overview

Iterators in Dy (represented by an `Iterator` data type) are used to represent collections or sequential calculations. An interesting property of iterators is that they are executed in a non-strict manner. One can also call it lazy evaluation - an expression in iterator is evaluated only when its value is actually needed.

This type supports the following mixins: [`Lookup`](Mixins#lookup).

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

A literal form of an iterator is no more than a syntax sugar for the following definition:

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

let x = it.ElementAt(0) //Outputs "Preparing x" and returns 7
let y = it.ElementAt(1) //Outputs "Now let's take a look at y" and returns 13
let z = it.ElementAt(2) //Outputs "Last but not least - z" and returns 42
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
let x = it.ElementAt(0) //Returns (x: 20, y: 13, z: 42)
let y = it.ElementAt(1) //Returns (x: 20, y: -29, z: 42)
let z = it.ElementAt(2) //Returns (x: 20, y: -29, z: 840)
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
# Early exit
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
# Nested iterators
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

foo().ToArray() //[1,[2,3]]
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

foo().ToArray() //[1,2,3]
```

it would generate a flat `[1,2,3]` array.

<a name="operators"></a>
# Operators

Iterators support the following standard operators:
* `==` (equals)
* `!=` (not equals)
* `!` (not): always return `false`
* `+` (concatenation): performs concatenation of iterators, similar to a static [`Concat`](#concat) function.
* `as` (casting): supports casting to `Array`, `Tuple`, `Set` and `Function`

Casting of iterator to a function creates a stateful function that can be used to invoke an iterator:

```swift
func iter() {
    yield 1
    yield 2
    yield 3
}

let fn = iter() as Function
print(fn()) //Outputs 1
print(fn()) //Outputs 2
print(fn()) //Outputs 3
```

Calls of this function do not alter the state of the original iterator.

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
Calculates a number of elements in an iterator. This method evaluates an iterator.

<a name="count"></a>
## Count

```swift
Count(predicate = nil)
```

Counts all elements in the sequence that satisfies the given `predicate`:

```swift
let xs = yields {3,5,1,6,2,4}
xs.Count(x => x % 2 == 0) //Returns: 3
```

If a `predicate` is not specified, simply performs a total count of elements.

<a name="slice"></a>
## Slice

```swift
Slice(index = 0, endIndex = nil)
```

Returns a new iterator with a slice of this iterator starting from an index `index` and ending with an index `endIndex`. If `endIndex` parameter is not provided the it is calculated automatically as `[iterator].Length() - index`. You can also do slicing with the range syntax like with other types, e.g. `xs[1..3]`. However, you should bear in mind that slicing might cause the whole iterator to be evaluated. For example, a slice `xs[-1..]` which returns the last element would evaluate the whole iterator.

<a name="reduce"></a>
## Reduce

```swift
Reduce(converter, initial = 0)
```

Reduces a sequence into a single value by applying a `converter` lambda to all of its elements. An `initial` parameter is used as an initial accumulating value. A `converter` value has the following signature: `(Any, Any) => Any`. It takes two values and reduces them to one. E.g. this is how `sum` can be implemented using `Reduce`:

```swift
let xs = yields { 1..10 }
let res = xs.Reduce(converter: (x, y) => x + y)
print(res) //Outputs: 55
```

<a name="take"></a>
## Take

```swift
Take(count)
```

Returns a specified number of elements from the start of a sequence. This function generates a new sequence.

<a name="takeWhile"></a>
## TakeWhile

```swift
TakeWhile(predicate)
```

Take elements from a sequence while a condition `predicate` is met. A `predicate` lambda has a signature `Any => Bool`. Generates a new sequence.

<a name="skip"></a>
## Skip

```swift
Skip(count)
```

Bypasses a specified number of elements and returns a sequence with the remaining elements. This function generates a new sequence.

<a name="skipWhile"></a>
## SkipWhile

```swift
SkipWhile(predicate)
```

Skips elements in a sequence while a condition, presented by `predicate` is met. A `predicate` lambda has a signature `Any => Bool`. Generates a new sequence.

<a name="first"></a>
## First

```swift
First()
```

Returns a first element from a sequence. If sequence is empty, returns `nil`.

<a name="last"></a>
## Last

```swift
Last()
```

Returns a last element from a sequence. If sequence is empty, returns `nil`.

<a name="single"></a>
## Single

```swift
Single()
```

Returns the only element of a sequence if a sequence contains a single element, otherwise returns `nil`.

<a name="element"></a>
## ElementAt

```swift
ElementAt(index)
```

Returns an element at a given `index`, can throw `@IndexOutOfRange` exception.

<a name="reverse"></a>
## Reverse

```swift
Reverse()
```

Reverses an iterator, so that a sequence `{1, 2, 3}` becomes `{3, 2, 1}`.

<a name="sort"></a>
## Sort

```swift
Sort(comparer = nil)
```

Returns a new sorted sequence. A `comparer` is a function that accepts two elements and returns an integer: `(Any, Any) => Integer`.

```swift
var seq = yields { 4,6,1,3,2,5 }
seq = seq.Sort((x,y) => x - y) //seq is {1,2,3,4,5,6}
```
If `comparer` is not provided, a default sorting algorithm is used (it assumes that values in array implement operators `==`, `!=`, `>` and `<`).

<a name="shuffle"></a>
## Shuffle

```swift
Shuffle()
```

Returns a new sequence shuffled using a random number generator.

<a name="map"></a>
## Map

```swift
Map(converter)
```

Loops over a sequence an applies a `converter` function to every element of a sequence. A `converter` lambda has the following signature: `Any => Any`, it takes a single value and returns a projected value. This function generates a new sequence.

<a name="filter"></a>
## Filter

```swift
Filter(predicate)
```

Loop over a sequence and return only those elements that match a provided `predicate` condition. An `predicate` lambda has the following signature: `Any => Bool`, it takes a single value and returns a boolean, indicating whether or not this value should be included in a resulting sequence. This function generates a new sequence.

<a name="fold"></a>
## Fold

```swift
Fold(seed = nil, accumulator)
```

Applies an `accumulator` function over a sequence. An optional `seed` value is used as the initial accumulator value. A singature of accumulator function is `(Any, Any) => Any`. The first argument is an accumulated value, the second - an element of a sequence.

This is how you can sum all elements in a sequence:

```swift
(0..10).Fold(accumulator: (acc, x) => acc + x)
```

<a name="any"></a>
## Any

```swift
Any(predicate)
```

Tests if at least one element of a sequence satisfies a given `predicate`.

<a name="all"></a>
## All

```swift
All(predicate)
```
Tests if all elements of a sequence satisfies a given `predicate`.

<a name="forEach"></a>
## ForEach

```swift
ForEach(action)
```

Takes an `action` function (which return value is ignored) and applies it to all elements of an iterator. The whole iterator is evaluated:

```swift
let xs = yields { 1..3 }
xs.ForEach(print)
```

Outputs:

```
1
2
3
```

<a name="contains"></a>
## Contains

```swift
Contains(value)
```
Checks if a sequence contains a specified `value`, returns `true` or `false`.

<a name="distinct"></a>
## Distinct
```swift
Distinct(selector = nil)
```

Select only unique entries from an iterator. A `selector` functor can be used to retrieve a desired value for comparison:

```swift
let xs = yields {
        (id: 1, stub: "F"),
        (id: 2, stub: "R"),
        (id: 2, stub: "Z")
    }
let ys = xs.Distinct(x => x.id)
```

<a name="toArray"></a>
## ToArray

```swift
ToArray()
```
Converts an iterator to an array.

<a name="toTuple"></a>
## ToTuple

```swift
ToTuple()
```
Converts an iterator to a tuple.

<a name="toDictionary"></a>
## ToDictionary

```swift
ToDictionary(keySelector, valueSelector = nil)
```

Converts an iterator to a [dictionary](#Dictionary), using provided key and value selectors. Both of these functions have the following signature: `Any => Any`. They accept an element of a sequence and returns a part of this element which would be used either as a key or as a value. `valueSelector` is optional, if it is not provided than the whole element is used as a value.

```swift
let xs = yields {
    (key: 1, value: "Foo"),
    (key: 2, value: "Bar"),
    (key: 3, value: "Zoo")
}
var map = xs.ToDictionary(selectKey: kv => kv.key, selectValue: kv => kv.value)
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

<a name="toSet"></a>
## ToSet
```swift
ToSet()
```

Converts an iterator to a [`set`](Set). As long as `Set` is a strict data type an iterator gets evaluated. As a result a program can fall into a non-termination loop if you have an infinite iterator.

<a name="static_methods"></a>
# Static methods

<a name="Iterator"></a>
## Iterator

```swift
Iterator(values...) //or Iterator.Iterator(values...)
```
A default constructor, creates a new instance of an iterator. This constructor is equivalent to a static `Concat` method.

Iterators support the following static methods:

<a name="concat"></a>
## Concat 

```swift
Iterator.Concat(values...)
```
Combines several iterators (or instances of any objects that can be converted into an iterator) to a single iterator, e.g.:

```swift
var it = Iterator.Concat(yields {1,2,3}, yields {4,5,6})
it //Evaluates to {1,2,3,4,5,6}
```

<a name="range"></a>
## Range
```swift
Iterator.Range(start = 0, end = nil, step = 1, exclusive = false)
```

Creates a range of values. If you don't specify `to` an infinite range is created. For more details please refer to the article about [ranges](Ranges).

<a name="empty"></a>
## Empty
```swift
Iterator.Empty()
```

Creates an empty iterator.

<a name="repeat"></a>
## Repeat
```swift
Iterator.Repeat(value)
```

Creates an infinite iterator by repeating a given `value`. If this value is a function than it gets evaluated for every element of a resulting sequence.

