* [Overview](#overview)
* [Operators](#operators)
* [Properties](#properties) 
* [Methods](#methods) 
* [Static methods](#statics) 
* [Constructors](#cons)

<a name="overview"></a>
# Overview

`ByteArray` data type is used to represent an array bytes with a support for read and write operations. Write operation is performed using `Write` method - data is always appended to end of the `ByteArray`. Read operation works like a cursor - it starts from the beggining of an array and advanced a read position:

```swift
let bar = ByteArray
bar.Write(42)
bar.Write("Foo")

let x = bar.Read(Integer)
print(bar.Position) //Outputs: 8 because 8-byte integer was read
```

This type supports the following mixins: [`Show`](Mixins#show).

<a name="operators"></a>
# Operators

`Result` support the following standard operators:
* `==` (equals): all comparisons are performed by reference
* `!=` (not equals)
* `!` (not): always returns `false`

<a name="properties"></a>
# Properties

<a name="position"></a>
## Position

```swift
Position
```

Returns a current position within the byte array which is used by [Read](#read) method.

<a name="#methods"></a>
# Methods

<a name="write"></a>
## Write

```swift
Write(value)
```

Append a `value` to the end of the byte array. Only primitive types are supported: `Integer`, `Float`, `Boolean`, `String` and `Char`. An attempt to write any other type would result in an `InvalidType` exception.

<a name="read"></a>
## Read

```swift
Read(typeInfo)
```

Read a sequential value from a byte array. Reading starts at index `0`, and the position if preserved within byte array. You have to specify an instance of which type your want to read, e.g.:

```swift
let bar = ByteArray()
bar.Write(42)
print(bar.Read(Integer)) //Outputs: 42
```

<a name="reset"></a>
## Reset

```swift
Reset()
```

Resets a current position within the byte array to `0`.

<a name="statics"></a>
# Static methods

<a name="byteArray"></a>
## ByteArray

```swift
ByteArray() //or ByteArray.ByteArray()
```

Creates a new instance of byte array.

<a name="concat"></a>
## Concat

```swift
ByteArray.Concat(first, second)
```

Concatenates two byte arrays (`first` and `second`) into a single byte array. Raises `InvalidType` if a type of either `first` or `second` parameter is not `ByteArray`.
