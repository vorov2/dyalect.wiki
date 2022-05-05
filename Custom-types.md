* [Overview](#overview)
* [Mixins](#mixins)
* [Constructors](#constructors)
* [Type annotations and mutable fields](#anno)
* [Initialization blocks](#inits)
* [Extending custom types](#methods)
* [Private constructors](#encap)
* [Properties](#properties)
* [Types and modules](#modules) 

<a name="overview"></a>
# Overview

Dyalect allows to define custom types. The syntax is as simple as it can be:

```swift
type Point(x, y)
```

The code above defines a type `Point` with a single *constructor* of the same name. You can reference this type by a name and create its instance using a constructor:

```swift
let p = Point(10, 12) //create an instance of a type
```

All custom types automatically support conversions to `Dictionary`, `Tuple` and `Array` using standard `as` operator:

```swift
let p = Point(10, 12)
let dict = p as Dictionary
let arr = p as Array
let xs = p as Tuple
```

Types can implement any number of standard and custom operations, including operators, conversion routines, etc. By default a type (like the one defined above) comes with default implementations of `Clone`, `Has`, `GetType` and `ToString` methods:

```swift
print(p.ToString()) //Outputs: "[type:Point]"
```

You can provide your own implementations by hand or implement one of the standard [mixins](Mixins). 

<a name="mixins"></a>
# Mixins

When you use mixins the required implementations can be generated for your automatically:

```swift
type Point(x, y) with Show
let p = Point(10, 12)
print(p.ToString()) //Outputs: "Point(x: 10, y: 12)"
```

In order to pattern match your types you have to implement two operations - `Length` (that returns a total number of elements) and an indexer. It can be done manually like so:

```swift
func Point.Length() => 2 //We have a fixed number of elements

func get Point[index] {
    if index == 0 {
        this.x
    } else if index == 1 {
        this.y
    } else {
        throw @IndexOutOfRange
    }
}
```

However it is possible to implement these members automatically be inheriting a [`Lookup`](Mixins#lookup) mixin:

```swift
type Point(x, y) with Show, Lookup

let p = Point(10, 12)
match p {
    Point(x, y) => print(x + y) //Prints: 22
}
```

You can read more about mixins in the [separate article](Mixins).

<a name="constructors"></a>
# Constructors

Types in Dyalect can define multiple constructors. Type `Point` from our examples has a single constructor of the same name as the type itself. The definition in the form `Point(x, y)` is in fact a shortcut. This is how a full definition looks like:

```swift
type Point = Point(x, y)
```

This definition is completely equivalent to the former. Type names should always start with an uppercase letter, doing otherwise would cause a compilation error. The same works for constructors - only uppercase letters are allowed.

This is how you can define several constructors for a single type:

```swift
type Option = Some(x) or None()
    with Lookup
```

When a constructor has a different name that its containting type you should prefix it with a type name when creating instances:

```swift
let some = Option.Some(42)
let none = Option.None()
```

Both `some` and `none` are instances of the same type. However they are created with different constructors and you can extract these constructors in pattern matching:

```swift
match some {
    Some(x) => "We have an \(x)!",
    None() => "We've got nothing."
}
```

Bear in mind that the match above would match all constructors with names `Some` and `None`. If you want to limit those entries to instances of the type `Option` you should prefix them with the name of the type:

```swift
match some {
    Option.Some(x) => "We have an \(x)!",
    Option.None() => "We've got nothing."
}
```

As I already mentioned both `some` and `none` are instances of the same type:

```swift
if some is Option && none is Option {
    print("We've got an Option!")
}
```

<a name="anno"></a>
# Type annotations and mutable fields

You can use [type annotations](Functions#anno) in your constructors in exactly the same manner as in a function parameter list, e.g.:

```swift
type Point(Integer x, Integer y)
```

In the code sample above Dyalect compiler would generate run-time appropriate run-time checks. It means that type initialization like so:

```swift
let p = Point(12.2, 10)
```

would successfully compile but fail during execution. You can think of type annotations as of simplified and concise version of pattern matching.

Type annotations allow you to reference both built-in and custom types, e.g. a declaration like this:

```swift
type Rectangle(Point x, Point y)
```

is perfectly valid. If a custom type is defined in another module you can (optionally) prefix it with a module alias to prevent name clashing:

```swift
import mylib
type Rectangle(mylib.Point x, mylib.Point y)
```

As I already mentioned above all fields in autogenerated constructors are read-only by default. You can however override this behavior by explicit modifier like so:

```swift
type Foo(var x, y) with Collection
```

Now a field `x` is mutable and allows you to change its value at run-time, and field `y` remains immutable:

```swift
let f = Foo(12, 24)
f.x = 120 //Works
f.y = 240 //Raises an exception
```

Of course you can mix type annotations and mutability modifier:

```swift
type Bar(var Integer x, Float y, var tag)
    with Collection
```

In this case you won't be able to assign to mutable fields values of a different type than the one specified in constructor:

```swift
let b = Bar(x: 12, y: 1.34, tag: "additional info")
b.x = 42 //Works OK
b.x = "123" //Raises an exception
```

<a name="inits"></a>
# Initialization blocks

Sometimes you might need to add some logic to the type constructors - for example to perform validation or data correction. You can do this using _initialization blocks_:

```swift
type Nat(Integer x) {
    throw @InvalidValue(x) when x < 1
}
```

The code above implements an natural which is created using a single public `Nat` constructor. This constructor accepts an integer. We have also added precondition through initialization block - if a provided integer is 0 or less we raise an appropriate exception.

Initialization blocks also allows you to change the provided value:

```swift
type Nat(Integer x) {
    throw @InvalidValue(x) when x == 0
    x = -x when x < 0
}
```
Now we will only fail in a case of `0`, in other cases we will convert a given integer to a positive number.

Initialization blocks are not treated by the Dyalect compiler as functions - it is an error to use `return` and `yield` statements inside them.

Of course it is possible to use initialization blocks in more complex types with several constructor - every constructor in a type may have its own initialization block:

```swift
type Number =
    Even(x) {
        throw @InvalidValue(x) when x % 2 != 0
    } or
    Odd(x) {
        throw @InvalidValue(x) when x % 2 == 0
    }
```

<a name="methods"></a>
# Extending custom types

You can implement operators, instance and static functions for your types:

```swift
type Foo(value) with Lookup

static func Foo.FromInteger(Integer x) {
    Foo(x)
}

func Foo.ToInteger() {
    this.value
}

func Foo.ToString() {
    "Foo(" + this.value + ")"
}
```

All instance methods has a special `this` variable that is reference to a type itself:

```swift
type Option = Some(x) or None()
    with Lookup

func Option.ExtractValue() {
    if this is Some(x) {
        x
    }
}

print(some.ExtractValue()) //prints: 42
```

The same approach works for operators:

```swift
type Point(x, y) with Lookup

func Point + (other) {
    if other is Point(x, y) {
        Point(x + this.x, y + this.y)
    }
}

print(Point(1, 2) + Point(3, 4)) //prints: Point(x: 4, y: 6)
```


Of course, `this` is not available in static methods. This is how a static method can be defined for a type:

```swift
static func Point.Sum(fst, snd) {
    if fst is Point(x, y) && snd is Point(xx, yy) {
        return Point(x + xx, y + yy)
    } else if fst is Point {
        throw @InvalidType(snd.GetType())
    } else {
        throw @InvalidType(fst.GetType())
    }
}

//You can invoke a static method directly through a type name:
Point.Sum(Point(1,2), Point(3,4))

//However, it is an error to call a static method through an instance:
let p = Point(1, 2)
p.Sum(Point(1,2), Point(3,4)) //Generates an exception
```

Also you can add an ability to invoke your types like functions by adding a special `Call` method:

```swift
func Foo.Call(x, y) {
    Foo(x + y)
}

//usage:
var f = Foo(1)
f = f(2, 3)
print(f) //Outputs: "Foo(5)"
```


<a name="encap"></a>
# Private constructors

Type constructors can be marked as `private` in the following manner:

```swift
type Foo = Foo() or private Bar()
```

Here we have a `Foo` type with a public `Foo` constructor and a private `Bar` constructor. A private constructor can only be invoked inside a parent module, however you can pattern match against it in another module as well.

Private constructors can be used to disallow instantiation of a type outside of a module and for encapsulation purposes. For example, you can define a natural number type which can only be created through type conversion:

```swift
type Nat = private Nat(Integer x) {
    throw @InvalidValue(x) when x < 1
}

func Nat as Integer => Nat(this)
```

You can also hide complex type layout from use by making its actual constructor private and exposing construction functions instead:

Let's create a `Lazy` type which takes a function but executes it only once and caches the result. This type can be used for deferred evaluation:

```swift
type Lazy = private Lazy(var lambda, var cache)
```

The type declared above has a private constructor `Lazy` with two mutable fields - `lambda` and `cache`. This constructor can only be call inside parent module.

Let's implement a static function that would be used as a public constructor:

```swift
func defer(fn) {
    return Lazy(fn, nil)
}
```

This function allows us to create an instance of this type outside of its declaring module.

As we already know instance methods provide `this` constant - a reference to the instance of a type. They also have another special constant - `ini`. This is a reference to a tuple with initial set of data used to instantiate your type. With the help of `ini` you can access initialization data without the need to implement indexing operators:

```swift
func Lazy.Value() {
    if ini.lambda {
        ini.cache = ini.lambda()
        ini.lambda = nil //We no longer need it
    }
    return ini.cache
}
```


Ok, all is done. This is how we can initialize our newly created type:

```swift
//You can also fully qualify function name, e.g.: Lazy.Lazy
let thunk = defer(() => {
    print("Calculating...")
    2 + 2
})

print(thunk.Value())
print(thunk.Value())
```

The code above would output:

```
Calculating...
4
4
```

As you can see the value is calculated only once.

<a name="properties"></a>
# Properties

Properties are special functions declared with either `get` or `set` modifier which you can use like regular fields. Let's create a simple type to illustrate them:

```swift
type Box = private MakeBox(var value)

static func Box.Box() {
    Box.MakeBox(nil) //No initial value
}

func get Box.Value() {
    ini.value
}

func set Box.Value(val) {
    ini.value = val
}
```

This is how you can use properties:

```swift
let box = Box()

box.Value = 42 //Invoke "set Box.Value" function
print(box.Value) //Invoke "get Box.Value" function, outputs "42"
```

The code above outputs `42`. `get` and `set` functions are called `accessors`. It is possible to define only `get` accessor for read-only properties and even only `set` accessor for write-only properties. However the latter is not recommended.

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