* [Overview](#overview)
* [Standard mixins](#std)

<a name="overview"></a>
# Overview

_Mixins_ is a concept that allows to attach an existing implementation to [custom types](Custom-types). Mixin is basically a custom type definition that contains one more instance methods (operators or properties). As long as these methods have generic implementations they may be reused by other types.

Let's take an example:

```swift
type Date

func get Date.Year() => nil
func get Date.Month() => nil
func get Date.Day() => nil

func Date.IsLeapYear() => this.Year % 4 == 0
```

Here we have a type `Date` without a constructor (which means that you cannot instantiate it). This type defines several properties and a method. It assumes that an actual type would provide an actual implementation for three properties - `Year`, `Month` and `Day`.

By the way you can gain an access to all initialization values using a special _private access_ syntax (e.g. `this!privateField`). 

Now we can define another type that uses `Date` as a mixin:

```swift
type LocalDate(year, month, day, offset)
    with Date 

//Now we override base properties and use private access syntax
//to access initialization fields
func get LocalDate.Year() => this!year
func get LocalDate.Month() => this!month
func get LocalDate.Day() => this!day

let date = LocalDate(1984, 3, 12, 3)
print(date.Year) //Outputs: 1984
print(date.IsLeapYear()) //Outputs: true
```

Type `LocalDate` inherits all instance methods, operators and properties from a mixin and you can use them as native members of your type (or override them). Now you can also use a mixin in type checks like so:

```swift
let date = LocalDate(1984, 3, 12, TimeDelta(hours: 3))
print(date is LocalDate) //true
print(date is Date) //also true

func doSomethingWithDate(Date value) {
    //some code
}

func doSomethingWithLocalDate(LocalDate value) {
    //some code
}

//Our instance is accepted in both cases
doSomethingWithDate(date)
doSomethingWithLocalDate(date)
```

Typically you would defined a type without a constructor as mixin, however it is possible to use any type in a such way. However it is important to understand that when your type is beign used as a mixin it would be automatically closed for extensibility and you want be able to add any new members to it. An attempt to do so would raise `@TypeClosed` exception.

You can attach any number of mixins to your types:

```swift
type Mixin1
type Mixin2
... //implementation

type Foo() with Mixin1, Mixin2
let f = Foo()
print(f is Mixin1) //true
print(f is Mixin2) //also true
```

<a name="std"></a>
# Standard mixins

Dyalect comes with several standard mixins that are a part of it's type system. Most of these mixins can be used to provide automatic implementation of methods and operators. Some mixin however (such as `Disposable`, `Number` and `Functor`) do not provide an actual implementation but instead raise `@NotImplemented` exception, e.g:

```swift
func Disposable.Dispose() => throw @NotImplemented("Dispose")
```

However it is still possible to use these mixins as interfaces. For example, both [Integer](Integer) and [Float](Float) implement `Number` mixin and you can create generic functions that can accept both integers and floats, but nothing else:

```swift
func sum(Number x, Number y) {
    //Your logic
}
```

<a name="object"></a>
## Object

This mixin is implemented by default by all Dyalect types including custom types. 

Members:
* `!` (negation): a generic implementation for all types, not overridable
* `==` (equals): default implementation, performs reference comparison
* `!=` (not equals): default implementation, performs reference comparison
* [`Has`](Standard-methods#has): a generic implementation for all types, not overridable
* [`Clone`](Standard-methods#clone): a default implementation, creates a shallow copy
* [`ToString`](Standard-methods#toString): a default implementation, returns a name of a type

This mixin provides primitive default implementations for operations. Other built-in mixins (such as [`Identity`](#identity), [`Show`](#show) and [`Equality`](#equality)) can be used for alternate implementations for this operations.

<a name="identity"></a>
## Identity

Defines an alternate implementation of `Clone` method.

Members:
* `Clone`: doesn't create a copy but instead returns the same instance of an object

This mixin can be implemented by immutable types. This mixin contains an actual implementation of all its members.

<a name="show"></a>
## Show

Defines an alternate implementation of `ToString` method.

Members:
* `ToString`

By default `ToString` returns just a name of the type:

```
dy>type Foo(x, y)

dy>let f = Foo(1, 2)

dy>f.ToString()
"[type:Foo]" :: String
```

This mixin can be used to generate a different implementation of `ToString`:

```
dy>type Foo(x, y) with Show

dy>let f = Foo(1, 2)

dy>f.ToString()
"Foo(x: 1, y: 2)" :: String
```

This mixin contains an actual implementation of all its members.

<a name="equatable"></a>
## Equatable

Defines an alternate implementation of equality operators `==` and `!=`:

Members:
* `==` (equals)
* `!=` (not equals)

Default implementation of these operators provides reference comparison, implementation from this mixin provides structural comparison. This mixin contains an actual implementation of all its members.

<a name="functor"></a>
## Functor

Defines a `Call` method. This mixin is implemented by functions.

Members:
* `Call`: enables objects to be invoked like functions.

This mixin doesn't provide an actual implementation of its members - if you try to invoke them you will get a `@NotImplemented` exception.

<a name="disposable"></a>
## Disposable

Defines a `Disposable` method that can be used to release resources, this operation can be done automatically with the help of [`auto`](Variables#autos) variables.

Members:
* `Dispose`

This mixin doesn't provide an actual implementation of its members - if you try to invoke them you will get a `@NotImplemented` exception.

<a name="order"></a>
## Order

This mixin defines operators `>` (greater), `<` (lesser), `>=` (greater or equals) and `<=` (lesser or equals). This mixin is implemented by `Integer`, `Float`, `String`, `Char` and `Tuple`.

Members:
* `>` (greater)
* `<` (lesser)
* `>=` (greater or equals)
* `<=` (lesser or equals)

This mixin contains an actual implementation of all its members.

<a name="number"></a>
## Number

This is a common mixin for numbers and is implemented by types `Integer` and `Number`.

Members:

* `+` (addition)
* `-` (subtraction)
* `*` (multiplication)
* `\` (division)
* `-` (unary minus)
* `+` (unary plus)

This mixin doesn't provide an actual implementation of its members - if you try to invoke them you will get a `@NotImplemented` exception.

<a name="sequence"></a>
## Sequence

This mixin contains an implementation of `Iterate` method that can be used to convert an instance of an object to an [iterator](#Iterators). It is implemented by `Tuple`, `Array`, `String`, `Set`, `Dictionary` and `Variant`.

Members:
* `Iterate`

This is how it works with the custom types:

```
dy>type Triple(x, y, z) with Sequence

dy>let x = Triple(1, 2, 3)

dy>for y in x {
-->print(y)
-->}
1
2
3
```
This mixin contains an actual implementation of all its members.

<a name="container"></a>
## Container

This mixin provides an implementation of `in` operator. It is supported by `Tuple` and `Dictionary`.

Members:
* `in`: tests if a given key or field is contained within the instance

This mixin contains an actual implementation of all its members.

<a name="lookup"></a>
## Lookup

This mixin is implemented by `Tuple`, `Array`, `Dictionary`, `Set`, `Dictionary` and `String`. All [Variant](Variant) types also automatically implement this mixin as well.

Members:

* `Length` (returns a number of elements in collection)
* `[]`  (indexer, getter only)

These are the two operations that are required to deconstruct an instance using so called "tuple pattern", e.g. `(x, y, z)`.  This mixin contains an actual implementation of all its members.

<a name="collection"></a>
## Collection

This mixin inherits `Lookup` and all its members and adds a setter. It is implemented by `Tuple`, `Array`, `Set` and `Dictionary`.

Members:
* `[]` (indexer, setter)

This mixin contains an actual implementation of all its members.