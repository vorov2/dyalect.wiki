![](https://img.shields.io/badge/completed-80%25-yellowgreen.svg)

* [Basic principles](#basic_principles)
* [Line breaks](#line_breaks)
* [Everything is an expression](#everything_is_an_expression)


<a name="basic_principles"></a>
## Basic principles

Dy has a C style syntax, heavily inspired by such languages as Swift, Go and C#. Semicolons in Dy are optional, however you might need them if you want to place several statements on one line. For example, the following code doesn't need semicolons:

```swift
yield 1
yield 2
```

However this one does:

```swift
yield 1; yield 2
```

Like C Dy uses parens for grouping, e.g.:

```swift
var x = 12 + 6 / 3 //x equals 14
var y = (12 + 6) / 3 //x equals 6
```
Dy is not an identation sensitive language (like Python, for example). Instead Dy uses C style curly brackets for blocks of code:

```swift
if x > 0 {
    return x    
}
```

Actually, all the control structures in Dy *require* curly brackets while parens are completely optional. For example, this C# code is invalid in Dy and won't even compile:

```swift
if (x > 0)
    return x;
```

The same stays true for loops.

Dy:

```swift
while true {
    //My endless job
}
```

C#:

```c#
while (true)
    doSomething();
```

<a name="line_breaks"></a>
## Line breaks

Dy is a freeform language, which means that in most cases it would ignore line breaks as well. Sometimes however it might take them into account. Rules here are very intuitive, simple (and similar to Swift).

For example, the following code:

```swift
x = foo
(1, 2, 3)
```

means: write to `x` a value of `foo` and return a tuple `(1,2,3)`. Yes, Dy has tuples. And yes, `return` keyword is still here with us, but is optional (unless you want to break from a function early on).

Now the second code sample:

```swift
x = foo (1, 2, 3)
```

This one has a completely different meaning. It reads: call a function `foo` with three arguments (`1`, `2` and `3` respectively) and write the result to the variable `x`.

In this particular case Dy would take into account a line break while trying to decide whether we have a function call here or a tuple.

A similar thing with array and indexers. Return an array of one element:

```swift
x = foo
[1]
```

Get an element from an array with an index `1`:

```swift
x = foo[1]
```

Ok, let's move forward.

<a name="everything_is_an_expression"></a>
## Everything is an expression

Dy is an expression centric language, which means that almost everything in Dy is an expression. (By the way expression is something that always yields a value).

Consider the following code sample:

```swift
var x
if y < 0 {
    x = -y
} else {
    x = y
}
```

This code is correct, however Dy allows you to write it in a different manner:

```swift
var x = 
    if y < 0 {
        -y
    } else {
        y
    }
```

Actually even the block inside curly brackets can be used as an expression by itself!

```swift
var z = {
    var x = 2
    var y = 4
    x + y
}
```

Loops are expressions as well (and can even yield values):

```swift
var xs = [1, 2, 3, 5, 8]
var y = 
    for x in xs {
        if x % 2 == 0 {
            break x
        }
    }
y
```

The code above evaluates to `8`.