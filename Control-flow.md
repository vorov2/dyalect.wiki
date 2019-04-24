![](https://img.shields.io/badge/completed-80%25-yellowgreen.svg)

* [Conditions](#conditions)
* [Loops](#loops)
* [Control flow in loops](#control_flow_in_loops)

<a name="conditions"></a>
## Conditions

### if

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
var y = 
    if x < 0 {
        firstOption(x)
    } else if x == 0 {
        secondOption(x)
    } else {
        thirdOption(x)
    }
```

An `if` block can contain multiple `else if` blocks. Each block creates its own lexical scope. The `else` block is not required for both usages:

```swift
var x = if foo { 
    getValueForX()
}
```

Now, if condition `foo` is not met `x` would initialized with a default value (a `nil`).

<a name="loops"></a>
## Loops

### while

A `while` is a basic loop that executes a block of code as long as a given condition evaluates to `true`. Therefore you can easily write an endless loop like so:

```swift
while true {
    //this would never end :(
}
```

`while` also creates its own lexical scope.

### for

`for` expects an [iterator](iterators) (or an instance of a type that can be converted to an iterator) and loops through all the elements:

```swift
var xs = [1,2,3,4,5]
for x in xs {
    print(x)
}
```

That is the only form of `for` cycle that is supported in Dy. C style cycles are not supported.

`for` creates two lexical scope - one for a variable that is used to loop through elements and another for the block inside statement.

<a name="control_flow_in_loops"></a>
## Control flow in loops

Dy support the following statements to control loop execution: `continue`, `break` and `return` (if you are inside a function and want to escape from all the nested loops).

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

`break` has a more interesting behavior. If used without arguments it would escape from the current cycle. However it is possible to use `break` with an argument - an in this case it would fetch a value out of a loop. For example:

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