* [Overview](#overview)
* [Operators](#operators)
* [Fields](#fields) 
* [Methods](#methods) 
* [Constructors](#cons)

<a name="overview"></a>
# Overview

`Result` data type is a algebraic type that can be used to return values from functions when a result of a function execution can be either a success or a failure. It is an elegant replacement for `nil` in such cases:

```swift
func safeDiv(x, y) {
    return Result.Failure("Divide by zero.") when y is 0
    Result.Success(x / y)
}

match safeDiv(12, 0) {
    Result.Success(x) => { /* Do something with x */ },
    Result.Failure(str) => print("We have failed!", str)
}
```

`Result` type supports indexing and `Length` method, therefore pattern matching can be simplified:

```swift
if safeDiv(12, 0) is (x,) {
    //Do something with x
}
```

This type supports the following mixins: [`Lookup`](Mixins#lookup), [`Show`](Mixins#show).

<a name="operators"></a>
# Operators

`Result` support the following standard operators:
* `==` (equals)
* `!=` (not equals)
* `!` (not): always returns `false`
* `[]` (indexing): indexing operator can be used obtain a value of `value` field which always have index `0`, if an instance of a type is a [Failure](#failure) indexing would result in a `IndexOutOfRange` exception

<a name="#fields"></a>
# Fields

```swift
value
```

Returns a value provided to [Success](#success) constructor if an instance is a `Success`, otherwise raises `IndexOutOfRange` exception.

```swift
detail
```

Returns a value provided to [Failure](#failure) constructor if an instance is a `Failure`, otherwise raises `IndexOutOfRange` exception.

<a name="#methods"></a>
# Methods

<a name="clone"></a>
## Clone

```swift
Clone()
```

Works as an identity function. See article about [`Object`](Object#clone) for more details.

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
<a name="len"></a>
## Length

```swift
Length()
```

Returns `1` if this instance is a [Success](#success), otherwise - `0`.

<a name="value"></a>
## GetValue

```swift
GetValue()
```

Tries to return a value, provided to [Success](#success) constructor. This method can raise a `@Failure` exception if an instance of this type is a [Failure](#failure).

<a name="cons"></a>
# Constructors

<a name="success"></a>
## Success

```swift
Success(value = nil)
```

Creates a successful result. A `value` parameter normally contains a result of an operation, but is not required.

<a name="failure"></a>
## Failure

```swift
Failure(detail = nil)
```

Create a "failure". A `detail` parameter should normally include failure explanation, but is not required.