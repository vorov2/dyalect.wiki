* [Overview](#overview)
* [Static proeprties](#static_properties)
* [Static methods](#static_methods)

<a name="overview"></a>
# Overview

Interoperability between Dyalect and .NET is exposed through a special `Interop` type. This type allows to create native .NET types, invoke methods, properties, etc. In order to reference a type you should specify its full name as an `Interop` constructor argument, like so:

```swift
let obj = Interop("System.Uri,System")
```

If a type is a part of `mscorlib` you can omit assembly name like so:

```swift
let math = Interop("System.Math")
```

Once you have referenced a type you can directly invoke its static methods:

```swift
math.Round(12.2) //Evaluates to: 12
```

It is important to understand that `Interop` constructor doesn't return type information (an instance of `System.Type`), but rather a reference to the type itself. If you need a `System.Type` for a specific type you can use [`Interop.GetType`](#getType) method.

In Dyalect all the type members should start with a capital letter, however it is not the same for type members in .NET. Therefore if you need to invoke a public member that doesn't start from a capital letter you can use the following notation:

```swift
obj.[methodName](arg1, arg2)
```

If you enclose a method name in square brackets Dyalect will always assume that this a type member and not a field or index. For example in order to create a new instance of a type you need to invoke a type constructor in the following manner:

```swift
let _Uri = Interop("System.Uri,System")
let uri = _Uri.[new]("https://github.com/vorov2/dyalect/")
print(uri.[get_Host]()) //Prints: github.com
```

In the example above we have invoked a property `Host` using an underlying getter method. You can use this approach to invoke properties however you can also use property syntax:

```swift
print(uri.Host) //Also works
```

Dyalect tries to resolve overloaded methods dynamically, based on the type of arguments, however it might not be able to do so in all the cases. You can specify which method you need manually using [`Interop.GetMethod`](#getMethod) static method.

Default values for parameters are not currently processed and vararg parameters are treated as regular arrays. Dyalect tries to convert return values automatically but only does so for primitive types, e.g. it would perform automatic conversions from types `System.Int32` and `System.Int64` (to `Integer`), `System.Single` and `System.Double` (to `Double`), `System.String` (to Dyalect `String`), `System.Char` (to Dyalect `Char`), `System.Boolean` (to Dyalect `Bool`) and `null` reference to Dyalect `nil`. All other .NET types are not converted automatically but wrapped instead in the instance of `Interop`. You can manually convert them by invoking [`Interop.ConvertFrom`](#convertFrom) method.

`Interop` type is different from all other Dyalect types because its instances do not support any of standard Dyalect methods, including `ToString`, `Clone`, `Has`, etc. All member calls are processed by the underlying .NET object.

<a name="static_properties"></a>
# Static properties

For convenience `Interop` type exposes references to the most common types as properties. These properties are:
  * `Interop.Int32`
  * `Interop.Int64`
  * `Interop.UInt32`
  * `Interop.UInt64`
  * `Interop.Byte`
  * `Interop.SByte`
  * `Interop.Single`
  * `Interop.Double`
  * `Interop.Decimal`
  * `Interop.Char`
  * `Interop.String`
  * `Interop.Boolean`
  * `Interop.Array` (as a reference to `System.Array`)
  * `Interop.Type` (as a reference to `System.Type`)

<a name="static_methods"></a>
# Static methods

<a name="interop"></a>
## Interop
```swift
Interop(typeName) //or Interop.Interop(typeName)
```

Returns a reference to the specified type, accepts a full name of the type including assembly name (unless the type is in `mscorlib` when assembly name can be omitted).

<a name="getType"></a>
## Interop.GetType
```swift
Interop.GetType(typeName)
```

Returns type information (instance of `System.Type`) about the specified type, accepts a full name of the type including assembly name (unless the type is in `mscorlib` when assembly name can be omitted).

<a name="loadAssembly"></a>
## LoadAssembly
```swift
Interop.LoadAssembly(name)
```

Loads an assembly. A `name` argument should contain a fully qualified name of an assembly. This method returns `nil`. Once an assembly is loaded you can create types from this assembly using [`Interop`](@interop) method.

<a name="loadAssemblyFromFile"></a>
## LoadAssemblyFromFile
```swift
Interop.LoadAssemblyFromFile(path)
```

Loads an assembly from a specified file. This method returns `nil`. Once an assembly is loaded you can create types from this assembly using [`Interop`](@interop) method.

<a name="wrap"></a>
## Wrap
```swift
Interop.Wrap(value)
```

Wraps a given value into `Interop` type in order to pass to the external function. `Wrap` can be used to preserve an original type of Dyalect object and to prevent its automatic conversion to .NET type.

<a name="getMethod"></a>
## GetMethod
```swift
Interop.GetMethod(type, name, parameterTypes = nil, typeArguments = 0)
```

Obtains a reference to the method (`System.Reflection.MethodInfo`). The method is identified by its name, parameter types and number of type arguments (`typeArguments`, should be 0 for non generic methods). If `parameterTypes` is nil than the number and types of parameters are ignored and `GetMethod` yields the first successful match. If you pass `nil` instead of an actual parameter type than the type of the parameter is also ignored, however Dyalect would take into account the total number of parameters:

```swift
let _Foobar = Interop("Library.Foobar, MyLibrary")

//A non-generic method "DoSomeMagic" with three parameters of any type
var mi = Interop.GetMethod(_Foobar, "DoSomeMagic", 
    parameterTypes: [nil, nil, nil])

//A non-generic method "DoSomeMagic" with three parameters: an integer,
//any type and a string
var mi = Interop.GetMethod(_Foobar, "DoSomeMagic",
    parameterTypes: [Interop.Int32, nil, Interop.String])
```

After you have obtained a reference to the method you can specialize it by calling `MakeGenericMethod` or invoke by calling `Invoke`.

<a name="getField"></a>
## GetField
```swift
Interop.GetField(type, name)
```

Returns a reference to a field (`System.Reflection.FieldInfo`) with a specified `name` of the specified `type`. You can than interact with this field using `GetValue` and `SetValue` methods.

<a name="createArray"></a>
## CreateArray
```swift
Interop.CreateArray(type, size)
```

Creates a typed .NET array of the specified `size`, with the specified `type` of elements:

```swift
let arr = Interop.CreateArray(Interop.Int32, 3)
arr.[set_Item](0, 42)
```

<a name="convertTo"></a>
## ConvertTo
```swift
Interop.ConvertTo(type, value)
```

Converts a given `value` to the specified .NET type. The .NET type reference should be obtain either through `Interop` constructor or from one of the static `Interop` properties.

<a name="convertFrom"></a>
## ConvertFrom
```swift
Interop.ConvertFrom(value)
```

Converts a given instance of `Interop` type (that wraps a .NET type) to a native Dyalect type.

```swift
let arr = Interop.CreateArray(Interop.Int32, 3)
arr.[set_Item](0, 42)
arr.[set_Item](1, 420)
arr.[set_Item](2, 4200)
//xs is of type Array
let xs = Interop.ConvertFrom(arr)
print(xs) //Outputs: [42, 420, 4200]
```