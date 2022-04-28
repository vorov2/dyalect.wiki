* [Overview](#overview)
* [Methods](#methods)
    * [ToString](#toString)
    * [Clone](#clone)
    * [Has](#has)
    * [GetType](#getType) 

<a name="overview"></a>
# Overview

`Object` is a [mixin](Mixins) that is implemented by all Dyalect types - or to put it simple it is a root of all other Dyalect objects. It means that a type check in the form `(x is Object)` would evaluate to `true` for any `x`.

`Object` defines several methods that are supported by all Dyalect types (except of [`Interop`](Interop) type which translates all calls to the underlying .NET object). Dyalect built-in and user created types automatically provide default implementations of these methods. Methods `ToString` and `Clone` can be overriden by specific types and might have different behavior. Methods [`Has`](#has) and [`GetType`](#getType) has a universal generic implementation and can't be overriden.

You can create instances of `Object` directly in Dyalect code and all custom types automatically implement `Object` mixin.

<a name="methods"></a>
# Methods

<a name="toString"></a>
## ToString

```swift
ToString(format = nil)
```

This method returns a string representation of an object. There way how an object is serialized to a string is completely controlled by the specific type. `ToString` method accepts an optional `format` argument which can be used to control serialization. Some types however may completely ignore it. 

This method might produce a result which is close to an object literal but that is not the purpose of `ToString` method. Some types support special `ToLiteral` method that can be used to translate an object back to its literal form.

<a name="clone"></a>
## Clone

```swift
Clone()
```

`Clone` is a method without arguments that returns a copy of an object. A default behavior (which may be overriden by a specific type) is to return a shallow copy.

Immutable types (such as `Integer`, `Float`, `String` and `Char`) return themselves. Other built-in types (e.g. `Array`, `Tuple`, etc.) return a shallow copy.

<a name="has"></a>
## Has

```swift
Has(member)
```

`Has` checks if a given object has a specified instance member - a method, property or an operator. A `member` parameter expects a string, a member name:

```swift
let x = 42
x.Has("ToString") //Evaluates to true
```

You can also use this method to check if an object supports one of the standard operators:

```swift
12.Has("+")
```

This method has a generic implementation for all data types and cannot be overriden.

<a name="getType"></a>
## GetType

```swift
GetType()
```

`GetType` returns an object with the type information for current value. E.g. you can type check a value like so:

```swift
let x = 42
if x.GetType() == Integer {
    //Do something with an integer number
}
```

Of course you can achieve exactly the same behavior with [pattern matching](Pattern-matching):

```swift
let x = 42
if x is Integer {
    //Do something with an integer number
}
```

Type information is Dyalect is a separate type by itself, you can pass it functions, query its fields, etc.:

```swift
let t = 42.GetType()
print(t.name) //prints: Integer
print(t.code) //prints: a unique type ID
```

This method has a generic implementation for all data types and cannot be overriden.