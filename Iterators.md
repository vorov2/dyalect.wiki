* [Overview](#overview)
* [Iterators and for](#iterators_and_for)
* [Operators](#operators)
* [Methods](#methods)
* [Static methods](#static_methods)

<a name="overview"></a>
## Overview

Iterators in Dy are represented by an `Iterator` data type which is anyways based on function. One can probably call iterators special functions with one interesting distinction. While regular functions can execute, return some value and reset their local state for the second call, iterators preserve the state and even the position where your previous execution have completed. In other words iterator is a stateful function that can be called multiple times and execute its logic step by step.

In order to create an iterator you should return values from a function using a `yield` keyword instead of `return` (`return` is also allowed but it would break the iterator execution). Let's take an example:

```swift
func myIterator(x, y, z) {
    print("Preparing \(nameof(x))")
    yield x
    print("Now let's take a look at \(nameof(y))")
    yield y
    print("Last but not least - \(nameof(z))")
    yield z
}
```

We create an iterator by calling `myIterator` function. Iterator (as it was mentioned above) is also a function but it never accepts arguments. Let's examine its behavior in interactive console:

```
dy>var it = myIterator(7, 13, 42)

dy>it()
Preparing x
7 :: Integer

dy>it()
Now let's take a look at y
13 :: Integer

dy>it()
Lust but not least - z
42 :: Integer
```

We called this function three times, it memorized where it left and resumed execution. Function state (all changes to local variables) is also preserved:

```swift
func myIterator(x, y, z) {
    x += y 
    yield (x, y, z)
    y -= z
    yield (x, y, z)
    z *= x
    yield (x, y, z)
}
```

Now let's execute it in console:

```
dy>var it = myIterator(7, 13, 42)
dy>it()
(x: 20, y: 13, z: 42) :: Tuple
dy>it()
(x: 20, y: -29, z: 42) :: Tuple
dy>it()
(x: 20, y: -29, z: 840) :: Tuple
```

<a name="iterators_and_for"></a>
## Iterators and for

`for` cycle accepts iterators (in fact its the only way how it work). We can even use `myIterator` function created previously inside a `for`:

```swift
for x in myIterator(7, 13, 42) {
    print(x)
}
```

This would output:

```
(x: 20, y: 13, z: 42)
(x: 20, y: -29, z: 42)
(x: 20, y: -29, z: 840)
```

<a name="operators"></a>
## Operators

Iterators support the following standard operators:
* `==` (equals)
* `!=` (not equals)
* `!` (not): always return `false`

<a name="methods"></a>
## Methods

Iterators support the following standard methods:

* `toString()`: formats an instance of an iterator to a string. This method evaluates iterator.
* `len()`: calculates a number of elements in an iterator. This method evaluates iterator.
* `toArray()`: converts an iterator to an array.

<a name="static_methods"></a>
## Static methods

Iterators support the following static methods:

* `concat(values...)`: combines several iterators (or instances of any objects that can be converted into an iterator) to a single iterator.
