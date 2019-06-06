* [Conditions](#conditions)
    * [if](#if)
    * [??](#coalesce)
* [Loops](#loops)
    * [while](#while)
    * [for](#for)
* [Control flow in loops](#control_flow_in_loops)
    * [continue](#continue)
    * [break](#break)
    * [return](#return)

<a name="conditions"></a>
## Conditions

<a name="if"></a>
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

`if` can include multiple `else if` blocks. Each block creates its own lexical scope. The `else` block is not required for both usages:

```swift
var x = if foo { 
    getValueForX()
}
```

Now, if condition `foo` is not met, `x` would be initialized with a default value (a `nil`).

<a name="coalesce"></a>
## ??

An operator `??` returns its first operand if it equals `true`. Otherwise a second operand is returned:

```swift
nil ?? 42 //evaluates to 42
```

The code above is equivalent to:

```swift
if nil == true {
    nil
} else {
    42
}
```

All data types in Dy support implcicit conversion to booleans. To put it simple - all values except `false`, empty string, zero and `nil` are converted to `false`, everything else - to `true`. You can use this trick to check if a value is present:

```swift
var x //initialized with nil by default
x ?? 42 //evaluates to 42
```

<a name="loops"></a>
## Loops

<a name="while"></a>
### while

A `while` is a basic loop that executes a block of code as long as a given condition evaluates to `true`. Therefore you can easily write an endless loop like so:

```swift
while true {
    //this would never end :(
}
```

`while` also creates its own lexical scope.

<a name="for"></a>
### for

`for` expects an [iterator](iterators) (or an instance of a type that can be converted to an iterator) and loops through all the elements:

```swift
var xs = [1,2,3,4,5]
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

#### Guards

`for` loop supports so called guards:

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

#### Pattern matching

`for` loop supports [pattern matching](Pattern-matching). All patterns are supported, it is also possible to use nested patterns. `for` however behaves other than `match` expression. If match fails, `for` doesn't generate an exception but skips to the next iteration, e.g.:

```swift
for (x, 1) in [(1, 1), (1, 2), (2, 1)] {
    print(x, terminator: " ")
}
```

The code above would output `"1 2"`.

<a name="control_flow_in_loops"></a>
## Control flow in loops

<a name="continue"></a>
### continue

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
### break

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

<a name="return"></a>
### return

`return` can only be used inside a function to break execution and to return to a caller. In certain cases `return` can be used to escape from a nested loop:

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