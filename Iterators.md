![](https://img.shields.io/badge/completed-30%25-orange.svg)

* [Overview](#overview)
* [Iterators and for](#iterators_and_for)

<a name="overview"></a>
## Overview

Iterators in Dy is a separate `Iterator` data type which is anyways based on function. One can probably call iterators special functions with one interesting distinction. While regular functions can execute, return some value and reset their local state for the second call, iterators preserve the state and even the position where your previous execution have completed. In other words iterator is a stateful function that can be called multiple times and execute its logic step by step.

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