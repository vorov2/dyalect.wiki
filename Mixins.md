* [Overview](#overview)
* [Standard mixins](#std)

<a name="overview"></a>
# Overview

_Mixins_ is a concept that allows to attach an existing implementation to [custom types](Custom-types). Mixin is basically a custom type definition that contains one more instance methods (operators or properties). As long as these methods have generic implementations they may be reused by other types.

Let's take an example:

```swift
type Date

func get Date.Year => ini[0]
func get Date.Month => ini[1]
func get Date.Day => ini[2]

func Date.IsLeapYear() => this.Year % 4 == 0
```

Here we have a type `Date` without a constructor (which means that you cannot instantiate it). This type defines several properties and a method. It assumes that an actual type would be initialized with three values - a year, a month and a day.

By the way you can gain an access to all initialization values using a special `ini` variables. Initialization values are always presented by a tuple (for constructor without argument you will get an empty tuple).

Now we can defined another type that uses `Date` as a mixin:

```swift
type LocalDate(year, month, day, offset)
    with Date
func get LocalDate.Offset => ini.offset

let date = LocalDate(1984, 3, 12, TimeDelta(hours: 3))
print(date.Year) //Outputs: 1984
print(date.IsLeapYear()) //Outputs: true
```

Type `LocalDate` inherits all instance methods, operators and properties from a mixin and you can use them as native members of your type. Now you can also use a mixin in type checks like so:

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

Dyalect comes with several standard mixins that are a part of it's type system. You use these mixins in your code however it is important to understand that all members in these mixins have no implementation, or to be more precise, are implemented like so:

```swift
func Collection.Length() => throw @NotImplemented("Length")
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
* `!` (negation)
* `==` (equals)
* `!=` (not equals)
* [`Has`](Standard-methods#has)
* [`Clone`](Standard-methods#clone)
* [`ToString`](Standard-methods#toString)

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

<a name="comparable"></a>
## Comparable

This mixin defines operators `>` (greater), `<` (lesser), `>=` (greater or equals) and `<=` (lesser or equals). This mixin is implemented by `Integer`, `Float`, `String`, `Char` and `Tuple`.

Members:
* `>` (greater)
* `<` (lesser)
* `>=` (greater or equals)
* `<=` (lesser or equals)

<a name="collection"></a>
## Collection

This mixin is implemented by `Tuple`, `Array`, `Dictionary`, `Set` and `String`. All [Variant](Variant) types also automatically implement this mixin as well.

Members:

* `Length` (returns a number of elements in collection)
* `[]`  (indexer, getter only)

These are the two operations that are required to deconstruct an instance using so called "tuple pattern", e.g. `(x, y, z)`. 

<a name="bounded"></a>
## Bounded

This is implemented by `Bool`, `Integer`, `Float` and `Char`.

Members:

* `Max` (returns a maximum value for a type)
* `Min` (returns a minimum value for a type)