* [Overview](#overview)
* [Type annotations and mutable fields](#anno)
* [Initialization blocks](#inits)
* [Private constructors](#encap)
* [Extending custom types](#methods)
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
let typeInfo = Point
print(typeInfo.name) //prints: Point
print(typeInfo.code) //prints unique type ID

let p = Point(10, 12) //create an instance of a type
```

You can access fields by names (`x` and `y`) or by positional indices:

```swift
print(p.x) //prints: 10
print(p.y) //prints: 12
print(p[0]) //prints: 10
print(p[1]) //prints: 12
```

Dyalect generates implementations of indexers so that code above can work without any additional programming. It also generates implementations of `Length` (length measurement) and equality operators. As a result you can pattern match your types like so:

```swift
match p {
    Point(x, y) => print(x + y) //Prints: 22
}
```

Bear in mind that by default all fields in constructors are read-only, so you won't be able to change their values, e.g. the following code would raise an exception:

```swift
let p = Point(x: 1, y: 2)
p.x = 10
```

Last but not least Dyalect also provides an implementation of `ToString` method:

```swift
print(p.ToString()) //Prints: "Point(x: 10, y: 12)"
```

Types in Dyalect can define multiple constructors. Type `Point` from our examples has a single constructor of the same name as the type itself. The definition in the form `Point(x, y)` is in fact a shortcut. This is how a full definition looks like:

```swift
type Point = Point(x, y)
```

This definition is completely equivalent to the former. Type names should always start with an uppercase letter, doing otherwise would cause a compilation error. The same works for constructors - only uppercase letters are allowed.

You can define both public (a default behavior) and _private constructors_. Private constructors can only be invoked withing the parent module. You can use a `private` modifier to declare a private constructor.

```swift
type Foo = Foo(x) //Public constructors

type Bar = private Bar(x) //Private constructor
```

As we have already mentioned types can have multiple constructors:

```swift
type Option = Some(x) or None()
```

You can also mix public and private constructors inside a single type declaration.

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

Bear in mind that the match above would match any constructors with the names `Some` and `None`. If you want to limit those entries to instances of the type `Option` you should write like so:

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

You can define any number of constructors for the same type. You can also extend the behavior of your types with methods and operators.

You can reference a current instance of a type in methods and operators through a special `this` constant:

```swift
func Option.ExtractValue() {
    if this is Some(x) {
        x
    }
}

print(some.ExtractValue()) //prints: 42

func Point + (other) {
    if other is Point(x, y) {
        Point(x + this.x, y + this.y)
    }
}

print(Point(1, 2) + Point(3, 4)) //prints: Point(x: 4, y: 6)
```

Of course, `this` is not available in static methods (except of constructors). This is how a static method can be defined for a type:

```swift
static func Point.Sum(fst, snd) {
    if fst is Point(x, y) && snd is Point(xx, yy) {
        return new Point(x + xx, y + yy)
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
type Foo(var x, y)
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

<a name="encap"></a>
# Private constructors

Type constructors can be marker as `private` in the following manner:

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
static func defer(fn) {
    return Lazy(fn, nil)
}
```

This function allows us to create an instance of this type outside of its declaring module.

Now we only need a `Value` function that can be implemented like so:

```swift
func Lazy.Value() {
    if this.lambda {
        this.cache = this.lambda()
        this.lambda = nil //We no longer need it
    }
    return this.cache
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

<a name="methods"></a>
# Extending custom types

You can implement operators, instance and static functions for your types:

```swift
type Foo(value)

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

All instance methods has a special `this` variable that is reference to a type itself. Instance method also provides another special variable `ini` that is a reference to a tuple with initial set of data used to instantiate your type. It can be useful in some cases:

```swift
type Point(x, y)

//Custom indexer
func get Point[index] {
    if index == 0 {
        //using this.x would hang a program with
        //permantent recursion
        ini.x 
    } else if index == 1 {
        ini.y
    } else {
        throw @IndexOutOfRange(index)
    }
}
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

<a name="properties"></a>
# Properties

Properties are special functions declared with either `get` or `set` modifier which you can use like regular fields. Let's create a simple type to illustrate them:

```swift
type Box = private MakeBox(var value)

static func Box.Box() {
    Box.MakeBox(nil) //No initial value
}

func get Box.Value() {
    this.value
}

func set Box.Value(val) {
    this.value = val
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