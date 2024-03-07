* [Conditions](#conditions)
    * [Conditional operator](#if)
    * [Ternary operator](#ternary)
    * [Null coalescing operator](#coalesce)
    * [Guards](#guards)
    * [Pattern matching](#match)
* [Loops](#loops)
    * [while](#while)
    * [do / while](#dowhile)
    * [for](#for)
* [Control flow in loops](#control_flow_in_loops)
    * [continue](#continue)
    * [break](#break)
    * [return](#return)

<a name="conditions"></a>
# Conditions

<a name="if"></a>
## Conditional operator

In Dy `if` can be used as both expression and statement. Statement usage:

```swift
if x < 0 {
    firstOption(x)
} else if x == 0 {
    secondOption(x)
} else {
    thirdOption(x)
}
```

Expression usage:

```swift
let y = 
    if x < 0 {
        firstOption(x)
    } else if x == 0 {
        secondOption(x)
    } else {
        thirdOption(x)
    }
```

`if` can include multiple `else if` blocks. Each block creates its own lexical scope. The `else` block is not required for both usages:

```swift
let x = if foo { 
    getValueForX()
}
```

Now, if condition `foo` is not met, `x` would be initialized with a default value (a `nil`).

<a name="ternary"></a>
## Ternary operator

A ternary operator is a shortcut version of `if`, that can also be used in an expression context:

```swift
var res = x is nil ? y : x
```

It shares it syntax with other C-style languages like C#. Ternary operators can be nested, enabling an ability to create complex conditions:

```swift
var res = x > 0 
   ? x : x < 0 
   ? -x : throw @ArgumentError("x")
```
<a name="coalesce"></a>
## Null coalescing operator

An operator `??` returns its first operand if it equals `true`. Otherwise a second operand is returned:

```swift
let x = nil
x ?? 42 //evaluates to 42
```

The code above is equivalent to:

```swift
let x = nil
if x != nil {
    x
} else {
    42
}
```

All data types in Dy support implicit conversion to booleans. To put it simple: `false` and `nil` are treated as `false`, everything else - as `true`. You can use this trick to check if a value is present:

```swift
var x //initialized with nil by default
x ?? 42 //evaluates to 42
```

<a name="Guards"></a>
## Guards

Dy provides a support for _statement guards_. Statement guards are a syntax sugar that allows you to write more concise and readable code. Compare the two:

```swift
//For illustration purposes only
func safeDiv(x, y) {
    if y == 0 {
        return 0
    }
    return x / y
}
```

and

```swift
func safeDiv(x, y) {
    return 0 when y == 0
    x / y
}
```

Guards make the code more declarative and reduce the number of `{ }` blocks.

Basically, a statement guard is a regular statement which is immediately followed by `when` keyword and a condition, e.g.:

```swift
var x = 0
x += 1 when x < 1
print(x)
```

The code above would output `1`. However the following code:

```swift
var x = 0
x += 1 when x < 0
print(x)
```

would output `0`.

Is is convinient to use guards in conjuction with `throw` statement like so:

```swift
throw @ArgumentNil when arg is nil
```

<a name="match"></a>
## Pattern matching

[Pattern matching](Pattern-matching) can be seen as a more advanced alternative to `if` construct. For example, an `if` expression above can be rewritten like so:

```swift
let y = 
    match x {
        <0 => firstOption(x),
        0 => secondOption(x),
        _ => thirdOption(x)
    }
```

Pattern matching allows you to match a given value with a set of predefined patterns, making code more concise and declarative. It is discussed in a [separate article](Pattern-matching).

<a name="loops"></a>
# Loops

<a name="while"></a>

## while

A `while` is a basic loop that executes a block of code as long as a given condition evaluates to `true`. Therefore you can easily write an endless loop like so:
```swift
while true {
    //this would never end :(
}
```
`while` also creates its own lexical scope.

<a name="dowhile"></a>

## do / while
The `do / while` statement is similar to `while` with the only exception - it executes hte provided code block at least once, e.g.:

```swift
while false {
    //never executes
}
do {
    //executes once
} while false
```

`do / while` creates its own lexical scope in the same way as `while`.

<a name="for"></a>

## for

`for` expects an [iterator](iterators) (or an instance of a type, that can be converted to an iterator) and loops through all of its elements:

```swift
let xs = [1,2,3,4,5]
for x in xs {
    print(x, terminator: " ")
}
```

The code above would output `"1 2 3 4 5"`.
You can use an iterator directly inside `for`:

```swift
func it() {
    yield 1
    yield 2
}

for x in it() {
    print(x, terminator: " ")
}
```

The code above would output `"1 2"`.

`for` creates two lexical scopes - one for a variable that is used to loop through the elements and another for the block inside curly brackets.

Also `for` loop supports so called guards:

```swift
for x in [1..10] when x % 2 == 0 {
    //Do something with x
}
```

The code snippet above is equivalent to:

```swift
for x in [1..10] {
    if x % 2 == 0 {
        //Do something with x
    }
}
```

Last but not least, `for` loop supports [pattern matching](Pattern-matching). All patterns are supported, it is also possible to use nested patterns. `for`, however, behaves other than `match` expression. If match fails, `for` doesn't generate an exception, but skips to the next iteration, e.g.:

```swift
for (x, 1) in [(1, 1), (1, 2), (2, 1)] {
    print(x, terminator: " ")
}
```

The code above would output `"1 2"`.

<a name="control_flow_in_loops"></a>

# Control flow in loops

<a name="continue"></a>

## continue

`continue` has a simple behavior - it doesn't accept any arguments and simply skips to the next iteration of a cycle, e.g.:

```swift
var inc = 0;
while true {
    if inc % 2 == 0 {
         continue
    }
    inc += 1
}
```

<a name="break"></a>

## break

`break` has a more interesting behavior. If used without arguments, it would escape from the current cycle. However, it is possible to use `break` with an argument - an in this case it would fetch a value out of a loop. For example:

```swift
var firstEven =
     for x in xs {
         //Break the cycle and fetch the first even
         //number out of it
         if x % 2 == 0 {
             break x
         }
     }
```

The code sample above would assign `firstEven` with the first even number from a sequence `xs` (or with a `nil` if no even numbers where found).

<a name="return"></a>

## return

`return` can only be used inside a function to break execution and to return to a caller. In certain cases, `return` can be used to escape from a nested loop:

```swift
func nestedLoop() {
    for x in xs {
        for y in ys {
            if cond() {
                return
            }
        }
    }
}
```

Of course it is possible to return a value with a `return` statement like so:

```swift
func sum(x, y) {
    return x + y
}
```

However, using a `return` statement in the code sample above is not even required - a function would automatically return the value of its last expression. So, the `sum` function above is equivalent to the following:

```swift
func sum(x, y) {
    x + y
}
```