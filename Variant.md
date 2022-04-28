* [Overview](#overview) 
* [Operators](#operators)
* [Methods](#methods)

<a name="overview"></a>
# Overview

`Variant` is a special Dyalect type that can be used as a lightweight replacement for a custom type. Variants allows you to generate constructors and to use them in pattern matching, like so:

```swift
let x = Variant.Foo(42)

match x {
    Variant.Foo(x) => print(x) //Outputs: 42
}
```

You don't have to declare this constructors in advance. Moreover a constructor can accept any number of arguments, including arguments with labels:

```swift
let x1 = Variant.Foo() //Without arguments
let x2 = Variant.Foo(42) //With a single argument
let x3 = Variant.Foo(1, 2) //With multiple arguments

//With multiple named arguments:
let x4 = Variant.Foo(name: "John Doe", age: 14, gender: 'M')
```

Variants allows you to access elements both by indices and by names (if names were specified in constructor):

```swift
print(x4[0]) //Outputs: "John Doe"
print(x4.name) //Outputs: "John Doe"
print(x4.gender) //Outputs: 'M'
```

Dyalect provides a special syntax to simplify `Variant` construction:

```swift
let x = @Foo(42) //or Variant.Foo(42)

match x {
    //or Variant.Foo(x)
    @Foo(x) => print(x) //Outputs: 42
}
```

Variants in Dyalect are universally used to represent exceptions (and it is strictly recommended to use variants when generating your own exceptions):

```swift
func ensureNatural(x) {
    throw @ValueOutOfRange(x) when x == 0
    x < 0 ? -x : x
}

try {
    ensureNatural(42)
} catch {
    @ValueOutOfRange(x) => print("Invalid value", x)
}
```

If a variant doesn't have argument you can omit parentheses both in declaration and in pattern matching:

```swift
let x = @Foo
match x {
    @Foo => print("Success!")
}
```

All variants are immutable by default, however it is possible to create mutable variants in the same way as tuples:

```swift
let p = Point(var x: 12, var y: 34)
//Without "var" those would raise an IndexReadOnly exception
p.x = 120
p.y = 240
```

<a name="operators"></a>
# Operators

* `==` (equals)
* `!=` (not equals)
* `!` (not): always returns `false`
* `[]` (indexing): indexing can be used to obtain individual elements by either names or indices
* `as` (casting): supports casting to `Tuple`.

Variants (like tuples) use structural equality, e.g. `@Foo(1, 2) == @Foo(1, 2)` would evaluate to `true`.

<a name="methods"></a>
# Methods

<a name="clone"></a>
## Clone

```swift
Clone()
```

For an immutable variant works as an identity function - returns the same instance of a tuple. For a variant with mutable fields returns a shallow copy. See article about [`Object`](Object#clone) for more details.
<a name="has"></a>
## Has

```swift
Has(member)
```

`Has` checks if a given object has a specified instance member - a method, property or an operator. See article about [`Object`](Object#has) for more details.

<a name="getType"></a>
## GetType
```swift
GetType()
```
Returns an instance of `TypeInfo` with type information.

<a name="toString"></a>
## ToString
```swift
ToString()
```
Returns a string representation of this instance.

<a name="toLiteral"></a>
## ToLiteral

```swift
ToLiteral()
```

Returns a literal form a variant as a string, e.g.:

```swift
let x = @Person(name: "John", gender: 'M')

print(x.ToString()) //Outputs: "Variant.Person(name: John, gender: M)
print(x.ToLiteral()) //Outputs: "@Person(name: "John", gender: 'M')
```

<a name="len"></a>
## Length

```swift
Length()
```

Returns a number of value in this instance of `Variant`:

```swift
Foo().Length() //0
Foo(1).Length() //1
Foo(x: 1, y: 2).Length() //2
```

