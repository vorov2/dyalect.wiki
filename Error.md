* [Overview](#overview) 
* [Type members](#members)
    * [Operators](#operators)
    * [Fields](#props)
    * [Constructors](#cons)

<a name="overview"></a>
## Overview

`Error` is a special Dyalect type that is used to represent errors. It provides a convinient and structured way to handle exceptions. It is recommended to always throw instances of `Error` type when you generate exceptions, e.g.:

```swift
throw Error.DivideByZero()
```

An `Error` type is somewhat special - it looks like a regular type with multiple constructors, however, unlike other types, it can generate constructors on the fly. For example, the following code would work perfectly:

```swift
throw Error.MyCustomExeptionWithArguments(1, 2, 3)
```

You can also pattern match error inside a `catch` block (for more information refer to [exception hanlding](Exception-handling) article):

```swift
try {
    throw Error.Foo(42, 24)
} catch {
    Foo(x, y) => print(x + y) //Outputs: 66
}
```


<a name="members"></a>
## Type members

<a name="operators"></a>
### Operators

* `==` (equals)
* `!=` (not equals)
* `!` (not): always returns `false`

<a name="props"></a>
### Fields

#### code


Returns an exception code. All standard exceptions have unique codes, however all custom exceptions share the same code `601`.

#### detail

Returns a detailed description of an error.

#### items

Returns a tuple with all data items from this error object:

```swift
try {
    throw Error.Foo(1, "Foo", true)
} catch e {
    //Outputs: (1, Foo, true)
    print(e.items)
}
```

<a name="cons"></a>
### Constructors

As it was already mentioned the `Error` type can autogenerate constructors for you. However you can also generate standard exception. Here is a list of all constructors that would generate standard exception:


| Constructor            | Number of arguments             
|------------------------|-------------------
|ArgumentNotFound        | 0 or 2
|AssertFailed            | 0 or 1
|CollectionModified      | 0
|DivideByZero            | 0
|ExternalFunctionFailure | 0 or 2
|FormatException         | 0 or 1
|IndexOutOfRange         | 0 or 1
|IndexReadOnly           | 0 or 1
|InvalidType             | 0 or 1
|InvalidValue            | 0 or 1 or 2
|KeyAlreadyPresent       | 0 or 1
|KeyNotFound             | 0 or 1
|MatchFailed             | 0
|MultipleValuesForArgument| 0 or 2
|OperationNotSupported   | 0 or 2
|PrivateAccess           | 0
|PrivateNameAccess       | 0 or 1
|RequiredArgumentMissing | 0 or 2
|StackCorrupted          | 0
|StackOverflow           | 0
|TooManyArguments        | 0 or 3
|InvalidCast             | 0 or 2
