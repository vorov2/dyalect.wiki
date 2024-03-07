* [Arithmetic operators](#arithmetic_operators) 
* [Comparison and equality](#comparison_and_equality)
* [Logical](#logical)
* [Assignment](#assignment)
* [Compound assignment](#compound_assignment)
* [Method and field access](#access) 
* [Application operators](#apps)
* [Operator as](#as)
* [Operator nameof](#nameof)
* [Operator in](#in)
* [Coalesce operator](#coalesce)
* [Operator overloading](#operator_overloading)
* [Operators and methods](#opmethods)

<a name="arithmetic_operators"></a>
# Arithmetic operators

Dy supports the following arithmetic operators (operator priority is the same as in C style languages):

* Add two values `+`
* Subtract one value from another `-`
* Divide one value by another `\`
* Multiply one value by another `*`
* Calculate a reminder `%`

Additionally Dy supports two unary operators:

* Unary negation `-` (for primitives `-x` has the same effect as `0 - x`)
* Unary plus `+` (for primitives it does nothing)

<a name="comparison_and_equality"></a>
# Comparison and equality

Dy supports C style comparison and equality operators:

```swift
x == y //x equals y
x != y //x not equals y
x < y  //x lesser than y
x <= y //x equals or greater than y
x > y  //x greater than y
x >= y //x equals or greater than y
```

Equality operators `==` and `!=` are supported by all Dyalect types, however, comparison operators are not. If you try to apply comparison operators to a type that doesn't support it, a runtime exception is generated. Numbers (integers and floats), characters, tuples and strings are the only standard Dyalect types that support comparison operators.

<a name="logical"></a>
# Logical

Dy support an inversion operator `!`, a logical `and` operator `&&` and a logical `or` operator `||`. Their behavior is similar to that of C style languages. Logical `and`/`or` operators are lazy by their second argument, e.g.:

```swift
var x = 12
if x < 10 || x % 2 == 0 {
    //do something with x
}
```

In the code sample above, an expression `x % 2 == 0` is not evaluated at all.

An inversion operator `!` returns `true`, if its operand can be converted to `false` and returns `false` if its operand can be converted to `true`. All Dy types can be converted to booleans and therefore support inversion operator. Only `nils` (and `false` itself) are converted to `false`, everything else - to `true`.

<a name="assignment"></a>
# Assignment

An assignment operator `=` takes a value (calculated from the right-hand expression) and writes it either to a variable or indexer (on the left-hand side of an expression):

```swift
x = 2
xs[index] = 4
```

An assignment is not an expression. If it is used in a context, where an expression is required, a `nil` is fetched as a result of an assignment e.g.:

```swift
func foo(x) {
  x = x + x
}
```

The function `foo` above returns `nil`.

<a name="compound_assignment"></a>
# Compound assignment

A compound assignment operator executes an operation (with the variable on the left being the left operand) and then assigns the result to the variable on the left. Dy supports the following compound assignment operators:

* Multiply and assign (*=)
* Divide and assign (/=)
* Modulo and assign (%=)
* Add and assign (+=)
* Subtract and assign (-=)
* Null-coalescing assignment (??=)

```swift
var x = 2
x += 1 //x is 3
x ??= 42 //x is still 1

var y //y is nil
y ??= 42 //y is 42
```

<a name="access"></a>
# Method and field access

Dyalect has two operators (which are in fact a part of the language syntax) - _method access_ and _field access_. Method access operator is represented by a to (`.`) symbol and is used to invoke methods associated with types, e.g.:

```swift
let x = 12
let xStr = x.ToString()
```

Field access operator is a shortcut for an indexer, which can be used in cases when an index is a solid string, e.g.:

```swift
let xs = (name: "John", surname: "Doe")
xs.name //the same as xs["name"]
```

Both operators use the same dot (`.`) syntax. If a member name starts with an uppercase character, then a method access operator is used. If a member starts with a lowercase character, a field access operator is invoked.

<a name="apps"></a>
# Application operators

Dyalect has two function application operators `>>` and `<<`, which can be used in addition to regular function call syntax. 

The right application operator `>>` assumes that its left operand is an argument, and its right operand is a function:

```swift
func double(x) => x + x

print(12 >> double) //Outputs: 24

//The same as
print(double(12))
```

If a right operand is a function call expression, then left operand is added to the argument list as the very first argument:

```swift
func map(xs, fn) {
    for x in xs {
        yield fn(x)
    }
}

func toArray(xs) {
    let ys = []
    ys.AddRange(xs)
    ys
}

let xs = [1, 2, 3]
xs >> map(\x + x) >> toArray //Evaluates to [2, 4, 6]

//The same as above
toArray(map(xs, \x + x))
```

The left application operator `<<` assumes, that its left operand is a function, and its right operand is a function argument:

```swift
func double(x) => x + x

print(double << 12) //Outputs: 24
```

If a left operand is a function call, then right operand is append to the argument list:

```swift
func map(xs, fn) {
    for x in xs {
        yield fn(x)
    }
}

let xs = [1, 2, 3]
map(xs) << (\x + x)
```

Application operators can dramatically decrease (or even nullify) the number of parentheses. For example, we have a following set of functions:

```swift
func sum(x, y) => x + y
func sub(x, y) => x - y
func double(x) => x + x
func toString(x) => "result is \(x)"
```

We want to invoke them in a row - first subtraction, then addition, then double the result and finally format it to a string. This is how we can do that in a traditional manner:

```swift
toString(double(sum(sub(12, 3), 10)))
```

The code above doesn't seem very readable. This is how you can rewrite it, using right pipe `>>` operator:

```swift
12 >> sub(3) >> sum(10) >> double >> toString
```

And with a left pipe `<<` operator:

```swift
toString << double << sum(10) << sub(12) << 3
```

Bear in mind that these operators are not only different in associativity, but also in a way, how they treat function calls: right pipe `>>` appends its left operand to the head of an argument list and left pipe `<<` - to the tail.

<a name="as"></a>
# Operator as

Operator `as` is used to convert values to other types, e.g.:

```swift
let x = 42
print(x as String) //Outputs: "42"
```

If conversion is not possible, an `InvalidCast` exception is raised.

Operator `as` provides an extensible type conversion. You can add new type conversions (or override existing):

```swift
type Foo(Integer x)

func Foo as Integer { this. x }

let f = Foo(42)
print(f as Integer) //Outputs: "42"
```

<a name="nameof"></a>
# Operator nameof

`nameof` is a compiler defined function, that is executed in compile time and returns a "name" of a given expression. For example, if its argument is a variable, it returns a name of this variable; if it is a member access expression it returns a name of accessed member, etc.

```swift
nameof(foo) //returns "foo"
nameof(foo.ToString) //returns "toString"
```

<a name="in"></a>
# Operator in

`in` can be used to check, whether a given value is present in a collection. This operator is a syntax sugar for standard `contains` function, e.g. the call:

```swift
2 in [1,2,3]
```

is a complete equivalent to:

```swift
[1,2,3].Contains(2)
```

This operator supports regular collections such as [arrays](Array) and [tuples](Tuple), [dictionaries](Dictionary), [strings](String) and [sets](Set). For tuples and dictionaries, you can use `in` to check if a certain key exists in collection:

```swift
let dict = Dictionary()
dict["x"] = 42
print("x" in dict) //Prints: true

let xs = (x: 1, y: 2)
print("x" in xs) //Prints: true
print("z" in xs) //Prints: false
```

<a name="coalesce"></a>
# Coalesce operator

An operator `??` returns its first operand if it equals `true`. Otherwise, a second operand is returned:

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

<a name="operator_overloading"></a>
# Operator overloading

Dy allows to overload all comparison operators (`==` `!=` `>` `>=` `<=`), all arithmetic operators (`+` `-` `*` `\` `%`) including unary negation, indexing operators (so called getters and setters) and unary plus and an inversion operator `!`. It is possible to overload operators for primitive types:

```swift
func Integer +(other) {
    //do something weird
}
```


An indexer `[]` can be overloaded using two methods - a getter and a setter:

```swift
type Point

static func Point.Point(x, y) { } //Constructor

func get Point[index] { } //A getter

func set Point[index, value] { } //A setter
```

For more information about overloading please refer to the article about [methods](Functions#methods).

_Method access_ operator `"."` is a part of Dyalect syntax and cannot be overloaded.
