* [Arithmetic operators](#arithmetic_operators) 
* [Comparison and equality](#comparison_and_equality)
* [Logical](#logical)
* [Assignment](#assignment)
* [Compound assignment](#compound_assignment)
* [Method and field access](#access)
* [Operator nameof](#nameof)
* [Operator in](#in)
* [Operator using](#using)
* [Coalesce operator](#coalesce)
* [Null conditional operator](#null)
* [Operator overloading](#operator_overloading)
* [Operators and methods](#opmethods)

<a name="arithmetic_operators"></a>
## Arithmetic operators

Dy support the following arithmetic operators (operator priority is the same as in C style languages):

* Add two values `+`
* Subtract one value from another `-`
* Divide one value by another `\`
* Multiply one valye by another `*`
* Calculate a reminder `%`

Additionally Dy support two unary operators:

* Unary negation `-` (for primitives `-x` has the same effect as `0 - x`)
* Unary plus `+` (for primitives it does nothing)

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

An assignment is not an expression. If it is used in a context where an expression is required a `nil` is fetched as a result of an assigment e.g.:

```swift
func foo(x) {
  x = x + x
}
```

The function `foo` above returns `nil`.

<a name="compound_assignment"></a>
## Compound assignment

A compound assignment operator executes an operation (with the variable on the left being the left operand) and then assigns the result to the variable on the left. Dy supports the following compound assignment operators:

* Multiply and assign (*=)
* Divide and assign (/=)
* Modulo and assign (%=)
* Add and assign (+=)
* Subtract and assign (-=)
* Null-coalescing assignment (??=)

<a name="access"></a>
## Method and field access

Dyalect has two operators (which are in fact a part of the language syntax) - _method access_ and _field access_. Method access operator is represented by a to (`.`) symbol and is used to invoke methods associated with types, e.g.:

```swift
let x = 12
let xStr = x.toString()
```

Field access operator is a shortcut for an indexer, which can be used in cases when an index is a solid string, e.g.:

```swift
let xs = (name: "John", surname: "Doe")
xs::name //the same as xs["name"]
```

<a name="nameof"></a>
## Operator nameof
`nameof` is a compiler defined function that is executed in compile time and returns a "name" of a given expression. For example, if its argument is a varaible it returns a name of this variable; if it is a member access expession it returns a name of accessed member, etc.

```swift
nameof(foo)          //returns "foo"
nameof(foo.toString) //returns "toString"
```

<a name="in"></a>
## Operator in
`in` can be used to check whether a given value is present in a collection. This operator is a syntax sugar for standard `contains` function, e.g. the call:

```swift
2 in [1,2,3]
```

is a complete equivalent to:

```swift
[1,2,3].contains(2)
```

This operator supports regular collections such as [arrays](Array) and [tuples](Tuple), [dictionaries](Dictionary) and [sets](Set). For tuples and dictionaries you can `in` to check when a certain key exists in this collection:

```swift
let dict = Dictionary()
dict["x"] = 42
print("x" in dict) //Prints: true

let xs = (x: 1, y: 2)
print("x" in xs) //Prints: true
print("z" in xs) //Prints: false
```

<a name="using"></a>
## Operator using

`using` allows you to "open" a certain object in order to access its elements directly, without the need to prefix them with this object. A simple example:

```swift
using (var x: 1, y: 2)
print(::x) //Prints: 1
print(::y) //Prints: 2
::x = ::y * 2
print(::x) //Prints: 4
```

The code above is equivalent to:

```swift
let xs = (var x: 1, y: 2)
print(xs::x)
print(xs::y)
xs::x = xs::y * 2
print(xs::x)
```

You can use any expression right after the `using` keyword - it can be a function call, a literal expression, etc. In certain cases using can help you to keep your code concise.

You can use both indexer operator (`::`) and member access operator (`.`) along with the `using`:

```swift
using "Hello world"
.split(' ')[0] //Evaluates to: "Hello"
```

`using` works until the end of the current lexical scope, e.g.:

```swift
using 42
{
    using "Hello world"
    print(.getType()::name) //prints: String
}
print(.getType()::name) //prints: Integer
```

<a name="coalesce"></a>
## Coalesce operator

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
<a name="null"></a>
## Null conditional operator

In many cases you have to check if some value is `nil` before obtaining its methods, field, etc. Null conditional operator allows you to inline this logic in concise manner. All you have to do is prepend a dot `.` operator, `::`, `[]` or function call with a `?`:

```swift
foo?.bar?::zoo?()
```

The code above is a complete equivalent to:

```swift
if foo && foo.bar && foo.bar::zoo {
    foo.bar::zoo()
}
```

You can also use it with indexing operator:

```swift
let xs = getSomeTuple() //Obtain an instance of a tuple
let x = xs?["foo"]
```

If tuple from this code is `nil` than `x` would obtain a value of `nil` - Dyalect wouldn't try to obtain a field `foo` from a nil value. However if `xs` is not nil Dy would try to obtain this field anyways which might case `IndexOutOfRange` exception if this field is not present in the tuple. If this is not a desired behavior you can use [pattern matching](Pattern-matching):

```swift
if x is (foo: foo_value) {
    //Do something with foo_value
}
```

<a name="operator_overloading"></a>
## Operator overloading

Dy allows to overload all comparison operators (`==` `!=` `>` `>=` `<=`), all arithmetic operators (`+` `-` `*` `\` `%`) including unary negation, indexing operators (so called getters and setters) and unary plus and an inversion operator `!`. It is possible to overload operators for primitive types:

```swift
func Integer +(other) {
    //do something weird
}
```

For more information please refer to the article about [methods](Functions#methods).

<a name="opmethods"></a>
## Operators and methods

Dyalect has a notion of [methods](Functions#methods). Methods are functions that extend the behavior of types. Unlike regular functions that have an explicit list of all arguments methods have a special implicit `this` argument, a reference to an instance of a type.

In fact most of Dyalect operators is a syntax sugar over methods calls. For example, `x + y` is the same as `x.op_add(y)`. Sometimes it is useful to know the underlying method name, e.g. if you want to check if an object implements a certain operation using `has` method:

```swift
let x = 42
x.has("op_add")
```

<a name="oplist"></a>
This section contains a complete list of all Dyalect operators and their mappings to methods.

| Operator     | Method                     |
|--------------|----------------------------|
| `+`          | `op_add(other)`            |
| `-`          | `op_sub(other)`            |
| `*`          | `op_mul(other)`            |
| `/`          | `op_div(other)`            |
| `%`          | `op_rem(other)`            |
| `==`         | `op_eq(other)`             |
| `!=`         | `op_neq(other)`            |
| `>`          | `op_gt(other)`             |
| `<`          | `op_lt(other)`             |
| `>=`         | `op_gte(other)`            |
| `<=`         | `op_lte(other)`            |
| `+` (unary)  | `op_plus()`                |
| `-` (unary)  | `op_neg()`                 |
| `!` (unary)  | `op_not()`                 |
| `[]` (indexer)| `get` and `set`           |

An indexer (`[]`) can be overrided using two methods - `get` to support read operations and `set` to support write operations:

```swift
type Point

static func Point.Point(x, y) { } //Constructor
func Point.get(index) { } //Support read operations
func Point.set(index, value) { } //Support write operations
```

_Method access_ and _field access_ operators do not bound to methods (they are a part of Dyalect syntax) and cannot be overriden.

For more information about custom types (like the one in an example above) please refer to the article about [custom types](Custom-types).