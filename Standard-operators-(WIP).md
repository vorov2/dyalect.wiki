* [Comparison and equality](#comparison_and_equality)
* [Logical](#logical)
* [Assignment](#assignment)
* [Compound assignment](#compound_assignment)
* [Operator overloading](#operator_overloading)

<a name="comparison_and_equality"></a>
## Comparison and equality

Dy support C style comparison and equality operators:

```swift
x == y //x equals y
x != y //x not equals y
x < y  //x lesser than y
x <= y //x equals or greater than y
x > y  //x greater than y
x >= y //x equals or greater than y
```
Equality operators `==` and `!=` are supported by all Dyalect types, however comparison operators are not. If you try to apply comparison operators to a type that doesn't support it a runtime exception would be generated. Numbers (integers and floats) and strings are the only standard Dyalect types that support comparison operators.

<a name="logical"></a>
## Logical

Dy support an inversion operator `!`, a logical and operator `&&` and a logical or operator `||`. Their behavior is similar to that of C style languages. Logical and/or operators are lazy by their second argument, e.g.:

```swift
var x = 12
if x < 10 || x % 2 == 0 {
//do something with x
}
```

In the code sample above an expression `x % 2 == 0` is not evaluated at all.

An invesion operator `!` returns `true` if its operand is converted to `false` and `false` if its operand is converted to `true`. All Dy types can be converted to booleans. Zero numbers, empty strings and nils are converted to `false`, everything else - to `true`.

<a name="assignment"></a>
## Assignment

An assignment operator `=` takes a value (calculated from the right hand expression) and writes it either to a variable or indexer (on the left hand side of an expression):

```swift
x = 2
xs[index] = 4
```

An assignment is in its turn an expression and therefore returns a result of an assignment.

<a name="compound_assignment"></a>
## Compound assignment

A compound assignment operator executes an operation (with the variable on the left being the left operand) and then assigns the result to the variable on the left. Dy supports the following compound assignment operators:

* Multiply and assign (*=)
* Divide and assign (/=)
* Modulo and assign (%=)
* Add and assign (+=)
* Subtract and assign (-=)

<a name="operator_overloading"></a>
## Operator overloading