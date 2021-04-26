* [Basic principles](#basic_principles)
* [Variables](#vars)
* [Everything is an expression](#everything_is_an_expression)
* [Functions](#functions)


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

<a name="vars"></a>
## Variables

As you can see from the code above you cand declare a new variable using a `var` keyword like so:

```swift
var one = 1
var two = 2
```

The code above creates two variables in the proper meaning of this word - you can change their values any time you like:

```swift
one = 2
two = 1
```

However in a lot of cases such an operation doesn't really make sense. Why would you want your `one` variable return `2` when `two` returns `1`? Because of that Dy introduces a concept of read-only variables:

```swift
let one = 1
let two = 2
```

Now if you try to change a value of any of these you will get a compilation error. It makes sense to use `let` in most of the cases when you don't need or plan to change a value of variables. In other words it is a good idea to consider using `let` *by default*.

For a more in-depth discussion of variables you can refer to the [article](Variables) of the same name.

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
let x = 
    if y < 0 {
        -y
    } else {
        y
    }
```

Actually even the block inside curly brackets can be used as an expression by itself!

```swift
let z = {
    var x = 2
    var y = 4
    x + y
}
```

Loops are expressions as well (and can even yield values):

```swift
let xs = [1, 3, 5, 8]
let y = 
    for x in xs {
        if x % 2 == 0 {
            break x
        }
    }
y
```

The code above evaluates to `8`.

<a name="functions"></a>
## Functions

Dy like many other languages supports a concept of *first-class functions*. These are functions that can be treated like regular values. You can store them in variables, pass as arguments to other functions and so on. For example:

```swift
func filter(seq, predicate) {
    for x in seq when predicate(x) {
        yield x
    }
}

filter([1..10], x => x % 2 == 0)
```

An anonymous function can be created using a C# syntax:

```swift
(x, y) => x + y
```

However, while in C# such functions are fundamentally different from regular named functions, the only difference between them in Dy is the lack of a name for anonymous functions (and this name can be added by assigning a function to a variable):

```swift
let sum1 = (x, y) => x + y
func sum2(x, y) {
    x + y
}
```

You can reference both functions from this example by their name and use exactly in the same manner. Anonymous functions can even include a body with multiple statements:

```swift
let div = (x, y) => {
    if y < 0 {
        return (false, 0)
    }
    return (true, x / y)
}
```