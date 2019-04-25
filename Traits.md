![](https://img.shields.io/badge/completed-40%25-orange.svg)

 * [Overview](#overview)
 * [Overriding operators](#overriding_operators)

<a name="overview"></a>
## Overview

Traits in computer programming refer to a function or a set of functions that can be used to extend the standard behavior of a certain type. Trait in Dy is always a function that is attached to a type - either custom or standard. If you have a background in an object-oriented language such as C# you can think of Dy's traits as of class methods which are added after a class is already defined.

For example you can add new methods to primitive types such as integers or even to override basic operations.

In order to define a trait you should use regular function declaration syntax with an additional type specification, e.g.:

```swift
func String.reverse() {
}

//or if a method name is an operator:

func Integer +(other) {
}
```

You can also fully qualify the name of a type (and specify a name of a module where this type is declared):

```
func moduleName.TypeName.someAction(someArg) {
}
```

<a name="overriding_operators"></a>
## Overriding operators

Most of standard Dyalect operators are in fact traits. It means that you can support these operators for your own custom types and even override standard operators for primitives - for example, provide your own version of integer addition.

Dy allows to overload all comparison operators (`==` `!=` `>` `>=` `<=`), all arithmetic operators (`+` `-` `*` `\` `%`) including unary negation, unary plus and an inversion operator `!`. Bear in mind that subtraction and negation (as well as addition and unary plus) has the same symbolic name, and Dy distinguishes between them based on the number of parameters of a function:

```swift
func Integer - (other) { //subtraction
}

func Integer - () { //negation
}
```