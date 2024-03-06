* [Overview](#overview)
* [Constructors](#constructors)
* [Extending types](#extending)
* [Mixins](#mixins)
* [Initialization blocks](#inits)
* [Properties and indexers](#properties)
* [Static members](#static-members)
* [Functors](#functors)
* [Missing method](#missing)
* [Operators](#operators)
* [Types and modules](#modules) 

<a name="overview"></a>
# Overview

Dyalect allows to define custom types. The syntax is as simple as it can be:

```swift
type Point(x, y)
```

The code above defines a type `Point` with a single *constructor* of the same name. You can reference this type by a name and create its instances using a constructor:

```swift
let p = Point(10, 12) //create an instance of a type
```

You can declare any number of parameters or even go with no parameters at all. A simplest (while not necessarily very useful) type definition looks something like this:

```swift
type Void()
```

A constructor is basically a function with a body that is generated for you by a compiler. Because of that it shares typical function features such as type annotations, named parameters, default parameter values and so on.

```swift
//A variadic constructor with an optional argument
let Palette(colors..., String name = "Default")

let p1 = Palette("green", "blue", "red")
let p2 = Palette("yellow", "purple", "brown", name: "Favorite colors")
```

By default all custom types are immutable like tuples. You can change this by appending a `var` modifier to the name of a parameter:

```swift
type Point(var x, var y)
```

>That is not enough to make your type mutable - you have to implement indexing operations if you want to access or change values. But we will talk about it later.

For now, custom type seems pretty similar to a tuple, however it already provides a number of useful advantages - you can use type constraints, set default values and so on. Also, the actual type is different, and you have full control over the set of operations that your type supports.

<a name="constructors"></a>
# Constructors

Types in Dyalect can define multiple constructors. Types `Point`, `Void` and `Palette` from our examples above all have a single constructor of the same name as the type itself. The definition in the form `Point(x, y)` is in fact a shortcut. This is how a full definition looks like:

```swift
type Point = Point(x, y)
```

>Remember, type names should always start with an uppercase letter, doing otherwise would cause a compilation error. The same works for constructors - only uppercase letters are allowed.

This is how you can define several constructors for a single type:

```swift
type Maybe = Some(x) or None()
```

The number of constructors is not limited; however you might consider redesigning your type if it appears to have more than a hundred of those.

When a constructor has a different name than its containing type, you should qualify it with a type name, otherwise runtime environment won't be able to recognize which specific type you want to instantiate:

```swift
let some = Maybe.Some(42)
let none = Maybe.None()
```

Now `some` and `none` are created using different constructors but they are still of the same type, e.g. the following code:

```swift
some.GetType() == none.GetType()
```

would evaluate to `true`. The internal structure however is different - as well as the name of a constructor that was used to create an instance. By the way you can obtain a name of constructor using a built-in [`constructorName`](Standard-functions#constructorName) function:

```swift
print(constructorName(some)) //Prints "Some"
print(constructorName(non)) //Prints "None"
```

If it is difficult to get your head over a type with multiple constructors you can compare them to *enumerations* - a feature shared by many programming languages such as C#. For example, the `Maybe` type above can be presented in C# like so:

```csharp
enum Maybe
{
    None,
    Some
}

var some = Maybe.Some;
```

It works; however it is not possible to attach additional values to enumeration elements. `Maybe` type is normally used to present the result of an operation - whether an operation yield a meaningful value or not. In C# you would have to construct an additional type or use output parameters; in Dyalect you don't have to.

<a name="extending"></a>
# Extending types

By default, your type only supports the most basic operations - and their implementation is very simple and generic. Those operations are:

```ToString
Clone()
GetType()
Has(member)
```

You can read about them in article about [`Object`](Object).

Default implementations are not always useful. For example, if you invoke `ToString`, you will get a string `"[type:Maybe]"` which might not be extremely useful.

However, you can implement any number of operations, including built-in operators and methods, for your types.

Let's extend `Maybe` type from previous examples. We would need an ability to deconstruct this type (to obtain a value provided to `Some` constructor) using pattern matching.

In order to pattern match a type, we will need to implement `Length` method and an indexer:

```swift
type Maybe = Some(x) or None()

func Maybe.Length() {
    constructorName(this) == "Some" ? 1 : 0
}

func get Maybe[ix] {
    ix < this.Length() ? rawget(this, ix) : throw @IndexOutOfRange(ix)
}

//And a more useful ToString implementation
func Maybe.ToString() {
    this.Length() == 0 ? "Maybe.None()" : "Maybe.Some(" + this[0] + ")"
}
```

Now we can do the following:

```swift
let val = Maybe.Some(42)

//Pattern matching
if val is Maybe.Some(x) {
    print(x) //Output 42
}

print(val) //Outputs "Maybe.Some(42)"
```

Now we have a couple of things to explain here. First [`rawget`]("Standard-functions#rawget) (and [`rawset`](Standard-functions#rawset)) function: it allows to obtain a value from an object directly, ignoring any overrides of indexer functions if there any. You can't invoke an indexer inside an implementation of this specific indexer - otherwise it would cause a dead loop in your program.

Another feature is `this` variable. It is only available inside instance method and allows you to reference an instance of the type itself.

Ok, everything looks good, but we had to write quite some code for the most basic essential operations. Do we have a way to simplify this task? Yes. This is when [mixins](#Mixins) come to a rescue.

>Remember that you can mark your methods with `final` modifier if you don't want to allow overloading of these methods. `final` modifier would work for both instance and static methods, as well as for properties and indexers.

```swift
//Nobody would be able to change implementation of this method
final func Maybe.ToString() {
    this.Length() == 0 ? "Maybe.None()" : "Maybe.Some(" + this[0] + ")"
}
```

<a name="mixins"></a>
# Mixins

A mixin is a type (basically it can be any type) that defines a number of operations that can be inherited by your type. You can inherit from mixin in the following manner:

```swift
type Maybe = Some(x) or None() with Lookup, Show
```

Of course multiple inheritance is allowed.

Now your type would receive all operators and method defined in these mixins. Dyalect already comes with a number of [built-in mixins](Mixins#std) - a `Lookup` and `Show` are among of them.

`Lookup` defines method `Length` and a getter indexer. `Show` replaces standard and dull implementation of `ToString` with something more appealing.

Now the type definition above is a one-liner that is completely equivalent to your previous code - no need to code anything manually!

Mixins have another useful property - they extend type related information that is associated with your object. For example, the following code prints a buchs of `true`-s:

```swift
let some = Maybe.Some(42)
print(x is Maybe) //true
print(x is Lookup) //true
print(x is Show) //true
```

It means that you can use mixins as abstractions over your types.

You can create your own mixins (as I already mentioned these are just regular types with generic methods). Normally a mixin do not require any constructor at all as long as it would be never directly instantiated.

<a name="inits"></a>
# Initialization blocks

Sometimes you might need to glue in some initialization logic (or validation for that matter). That is the reason why custom types in Dyalect support initialization blocks:

```swift
type Nat(x) { //Natural numbers should be greater than 0
    throw @InvalidValue(x) when x <= 0
}
```

It is also possible to declare variables inside initialization blocks. These variables can be later accessed using a *private name access* syntax:

```swift
//No "Lookup" mixin, the internals are hidden
type Nat(x) {
    throw @InvalidValue(x) when x <= 0
    let num = x //This is a private we can access
}

let n = Nat(12)
print(n!num) //Outputs 12
```

Initialization blocks are not treated by the Dyalect compiler as functions - it is an error to use `return` and `yield` statements inside them.

Of course, it is possible to use initialization blocks in more complex types with several constructors - every constructor in a type may have its own initialization block:

```swift
type Number =
    Even(x) {
        throw @InvalidValue(x) when x % 2 != 0
    } or
    Odd(x) {
        throw @InvalidValue(x) when x % 2 == 0
    }
```

When a type has multiple constructors you can define both common initialization block and individual initialization blocks for each constructor:

```swift
type Foobar = {
        //Common initialization block
    }
    Foo(x) {
        //Initialization block for Foo
    } or
    Bar(x, y) {
        //Initialization block for Bar
    }
```

The code inside common initialization block is executed before any individual initialization blocks. Of course you can have only common initialization block or only individual initialization blocks.

<a name="cast"></a>
# Type conversions

All custom types automatically support conversions to `Dictionary`, `Tuple` and `Array` using standard `as` operator:

```swift
let p = Point(10, 12)
let dict = p as Dictionary //["x": 10, "y": 12]
let arr = p as Array //[10, 12]
let xs = p as Tuple //(x: 10, y: 12)
```

You can of course add any number of additional type conversions or override existing conversions:

```swift
type Int(x) with Lookup

func Int as Integer() => this.x
```

<a name="properties"></a>
# Properties and indexers

Properties are special functions declared with either `get` or `set` modifier. You can invoke a property as if it is a regular field. Let's create a simple type to illustrate them:

```swift
type Box(var value)

func get Box.Value() {
    this!value
}

func set Box.Value(val) {
    this!value = val
}
```

This is how you can use properties:

```swift
let box = Box()

box.Value = 42 //Invoke "set Box.Value" function
print(box.Value) //Invoke "get Box.Value" function, outputs "42"
```

The code above outputs `42`. `get` and `set` functions are called `accessors`. It is possible to define only `get` accessor for read-only properties and even only `set` accessor for write-only properties. However the latter is not recommended.

Dyalect also allows to define indexers - the syntax is similar:

```swift
type Triple(x, y, z)

func get Triple[index] {
    match index {
        0 => x,
        1 => y,
        2 => z,
        _ => throw @IndexOutOfRange(index)
    }
}

func set Triple[index, value] {
    match index {
        0 => this!x = value,
        1 => this!y = value,
        2 => this!z = value,
        _ => throw @IndexOutOfRange(index)
    }
}

let t = Triple(1, 2, 3)
t[0] += t[1]
print(t[0]) //Outputs 3
```

<a name="statics"></a>
# Static members

Static members are methods or properties that do not require an instance of a type. They are often used as additional type constructors. For example, type `Array` defines method `Empty` that can be used to create an array filled with some default values.

In order to declare a static member you should use a `static` modifier:

```swift
static func Triple.FromTuple(xs) {
    match xs {
        (x, y, z) => Triple(x, y, z),
        _ => throw @InvalidValue(xs)
    }
}

let xs = (1, 2, 3)
let t = Triple.FromTuple(xs)
```

<a name="functors"></a>
# Functors

Functor is an object that can act like a function. If Dyalect sees that you try to invoke a regular object like a function it checks if an object implements a special `Call` method - and if it does invokes it.

```swift
func Triple.Call(index) {
    this[index]
}

let xs = Truple(1, 2, 3)
print(xs(0)) //Outputs 1
```

Dyalect has a standard mixin [`Functor`](Mixins#functor). This mixin however doesn't provide an actual implementation for `Call` method (it throws `@NotImplemented` exception) but can be used as a contract - to specify that a type is a functor. Implementing this mixin is recommended but technically not required.

<a name="missing"></a>
# Missing method

What happens when you try to invoke a method that doesn't exist? The default behavior is an exception. However if you implement a special `MissingMethod` method all calls of non-existing methods would end up there:

```swift
type Foo()

func Foo.MissingMethod(methodName, args) {
    print(methodName, args)
}

let f = Foo()
print << f.Bar(10, 20) //prints "Bar,(10, 20)"
```

`MissingMethod` should accept two arguments - the first is a name of a missing method and a second is a tuple with arguments.

An instance `MissingMethod` would capture all invocations of non-existent instance methods, a static `MissingMethod` would do the same for missing static methods. 

<a name="operators"></a>
# Operators
You can define operators for your custom type. Dy allows to overload all comparison operators (`==` `!=` `>` `>=` `<=`), all arithmetic operators (`+` `-` `*` `\` `%`) including unary negation, indexing operators (so called getters, setters), unary plus, an inversion operator `!` and type conversion operator `as`.

For more information about operator overloading please refer to the aticle about [operators](Standard-operators).

<a name="modules"></a>
# Types and modules

When a type is defined in a different module you can't define any new constructors for this type. However you can a support for regular functions, both instance and static. Also in a case of name clashes you can prefix a name of a type with a module alias:

```swift
import mylib

let some = mylib.Option.Some(42)
match some {
    mylib.Option.Some(x) => print(x)
}
```