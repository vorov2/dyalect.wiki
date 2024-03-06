* [Overview](#overview)
* [Constructing other types](#cons)
* [Slicing](#slicing)

<a name="overview"></a>
# Overview

Dy has a built-in support for generating ranges of values. Ranges in Dy are [iterators](Iterators) and as a result are executed in a non-strict manner. At the very core ranges are close to `IEnumerable<>` in .NET.

Typically ranges can be instantiated using a static `Iterator.Range` method:

```swift
Iterator.Range(start = 0, end = nil, step = 1, exclusive = false)
```

`step` specifies a step, `start` and `end` - bounds. If `end` is not specified this method would generate an infinite range. An `exclusive` parameter allows you to specify if you want to exclude the `end` bound from the result, e.g. an exclusive range from `1` to `3` would consist of only two values `1, 2`, while an inclusive would have the whole three `1, 2, 3`.

You can feed method `Iterator.Range` with values of any type that support operations `+`, `-`, `>`, `<`, `>=` and `<=`. For example, integers, floats and chars would work here:

```swift
let xs = Iterator.Range(start: 1, end: 3) //A range of integers: { 1, 2, 3 }
let ys = Iterator.Range(start: 'a', end: 'c') //A range of chars: { 'a', 'b', 'c' }
```

Dy also offers a special syntax for ranges, so you would rarely need to invoke this function directly:

```swift
var xs = 1..5 //inclusive range of integers
xs = 1..<5 //exlcusive range of integers
xs = 1.. //infinite range starting from `1`
xs = ..5 //if a starting value is not specified a `0` is assumed by default
```

If you need to specify a step you can do it like so:

```swift
dy>1^3..10
{1, 4, 7, 10} :: Iterator

dy>^3..10
{0, 3, 6, 9} :: Iterator
```

If you don't specify a step a positive integer `1` is assumed by default:

```swift
dy>(-5..).take(5)
{-5, -4, -3, -2, -1} :: Iterator
```

As I already mentioned ranges are [iterators](Iterators), so everything that holds true for iterators would work here as well.


<a name="cons"></a>
# Constructing other types

Ranges can be used to construct other types. Of course, you can do it through regular iterator methods such as `ToArray` and `ToTuple`, however there is another, more elegant way.

If you initialize an array whose only element is range than an array is generated based on this range:

```swift
let arr = [1..5] //Generates an array [1,2,3,4,5]
```

The same works for tuples:

```swift
let xs = (1..5,) //Generate a tuple (1,2,3,4,5)
```

In the case of tuples do not forget a trailing comma! Otherwise parens would be treated like a regular grouping expression.


<a name="slicing"></a>
# Slicing

Range syntax can be used for slicing - e.g. to obtain a part of a given sequence (such as an [array](Array)) with the specified bounds. Slicing in Dy is supported through the `Slice` method:

```swift
Slice(index = 0, endIndex = nil)
```

Arguments `index` and `endIndex` can be used to specify indices of elements within the target collection.

For collection types such as arrays this method normally returns an iterator (and doesn't create any copies of data in memory, allowing you to iterate through an established set of elements with the given bounds). For strings however (and strings in Dy can also be treated as collection types) `Slice` returns a substring (which is a more logical and useful behavior).

As you can see from the signature above `index` by default is assumed to be `0` and `endIndex` is dynamically calculated. And of course you don't have to call this method directly (unless you really want to), because there is a nice indexing syntax for that:

```swift
let xs = [1..10]
xs.Slice(1, 2) //Returns {2, 3, 4}
xs[1..3] //The same as above, returns {2, 3, 4}
```

In fact you can omit either `index` argument, `endIndex` argument or even both:

```swift
xs[3..] //Returns {4, 5, 6, 7, 8, 9, 10}
xs[..3] //Returns {1, 2, 3}
xs[..] //Returns the whole sequence, basically converts a collection to an iterator
```

It is possible to use negative indices in slices. For example:

```swift
let str = "hello,world!"
print(str[-6..]) //prints "world!"
```

The slice in the code sample above means: "take the last 6 elements from a sequence" and prints a string `"world!"`.

```swift
print(xs[..-7]) //prints "hello"
```

Now we say: "*skip* the last 7 elements from a sequence", and a string `"hello"` is sent to console.
