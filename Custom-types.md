* [Overview](#overview)
* [Type annotations and mutable fields](#anno)
* [Custom constructors](#cons)
* [Extending custom types](#methods)
* [Types and modules](#modules)

<a name="overview"></a>
## Overview

Dyalect allows to define custom types. The syntax is as simple as it can be:

```swift
type Point(x, y)
```

The code above defines a type `Point` with a single *constructor* of the same name. You can reference this type by a name and create its instance using a constructor:

```swift
let typeInfo = Point
print(typeInfo::name) //prints: Point
print(typeInfo::id) //prints unique type ID (an integer number)

let p = Point(10, 12) //create an instance of a type
```

You can access fields by names (`x` and `y`) or by positional indices:

```swift
print(p::x) //prints: 10
print(p::y) //prints: 12
print(p[0]) //prints: 10
print(p[1]) //prints: 12
```

Dyalect generates implementations of indexers so that code above can work without any additional programming. It also generates implementations of `len` (length measurement) and equality operators. As a result you can pattern match your types like so:

```swift
match p {
    Point(x, y) => print(x + y) //Prints: 22
}
```

Bear in mind that by default all fields in constructors are read-only, so you won't be able to change their values, e.g. the following code would raise an exception:

```swift
let p = Point(x: 1, y: 2)
p::x = 10
```

Last but not least Dyalect also provides an implementation of `toString` method:

```swift
print(p.toString()) //Prints: "Point(x: 10, y: 12)"
```

Types in Dyalect can define multiple constructors. Type `Point` from our examples has a single constructor of the same name as the type itself. The definition in the form `Point(x, y)` is in fact a shortcut. This is how a full definition looks like:

```swift
type Point = Point(x, y)
```

This definition produces exactly the same type as the one above. Remember that both type names and constructor names should start with an uppercase letter. Doing otherwise would cause a compilation error. 

Types can have multiple constructors:

```swift
type Option = Some(x) or None()
```

When a constructor has a different name that its containting type you should prefix it with a type name when creating instances:

```swift
let some = Option.Some(42)
let none = Option.None()
```

Both `some` and `none` are instances of the same type. However they are created with different constructors and you can extract these constructors in pattern matching:

```swift
match some {
    Some(x) => "We have a \(x)!",
    None() => "We've got nothing."
}
```

Bear in mind that the match above would match any constructors with the names `Some` and `None`. If you want to limit those entries to instances of the type `Option` you should write like so:

```swift
match some {
    Option.Some(x) => "We have a \(x)!",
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

In you can access an instance of a type in methods and operators through a special `this` constant:

```swift
func Option.extractValue() {
    if this is Some(x) {
        x
    }
}

print(some.extractValue()) //prints: 42

func Point +(other) {
    if other is Point(x, y) {
        Point(x + this::x, y + this::y)
    }
}

print(Point(1, 2) + Point(3, 4)) //prints: Point(x: 4, y: 6)
```

Of course, `this` is not available in static methods if you wish to define some (as long as there is not instance yet). This is how a static method can be defined for a type:

```swift
static func Point.sum(fst, snd) {
    if fst is Point(x, y) && snd is Point(xx, yy) {
        return new Point(x + xx, y + yy)
    } else if fst is Point {
        throw Error.InvalidType(snd.getType()::name)
    } else {
        throw Error.InvalidType(fst.getType()::name)
    }
}
```

<a name="anno"></a>
## Type annotations and mutable fields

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
import my = lib/mytypes
type Rectangle(my::Point x, my::Point y)
```

As I already mentioned above all fields in autogenerated constructors are read-only by default. You can however override this behavior by explicit modifier like so:

```swift
type Foo(var x, y)
```

Now a field `x` is mutable and allows you to change its value at run-time, and field `y` remains immutable:

```swift
let f = Foo(12, 24)
f::x = 120 //Works
f::y = 240 //Raises an exception
```

Of course you can mix type annotations and mutability modifier:

```swift
type Bar(var Integer x, Float y, var tag)
```

In this case you won't be able to assign to mutable fields values of a different type than the one specified in constructor:

```swift
let b = Bar(x: 12, y: 1.34, tag: "additional info")
b::x = 42 //Works OK
b::x = "123" //Raises an exception
```

<a name="cons"></a>
## Custom constructors

First and foremost - it is an error to mix autogenerated constructors and manually written constructors. If you need to implement custom initialization logic than all type constructors should be implemented by hand.

Let's implement a `Lazy` type which takes a function but executes it only once and caches the result. This type can be used for deferred evaluation:

```swift
type Lazy using {
    var lambda = nil
    var cache = nil
}
```

Every manually implemented types should have an initialization block - code inside curly brackets that immediately follows a `using` keyword. Initialization block can be used to initialize private variables and constants that can be used by methods of your type. You can also integrate any custom logic you wish inside an initialization block.

This is how we can implement custom constructors:

```swift
static func Lazy.Lazy(fn) {
    //you can directly reference variables declared in initialization block
    let xs = private()
    xs::lambda = fn
}
```

We have used a special compiler defined `private` function which is only valid inside methods. This function returns all our private variables from an initialization block combined together in a tuple. You can change their values (if this variable was declared using `var` keyword.)

Constructors should be static functions. Also as mentioned before a name of a constructor should start with a capital letter. You don't have to return anything from a constructor. Moreover it is an error to use `return` statement inside constructors.

Now let's implement other logic:

```swift
func Lazy.value() {
    let xs = private()
    if xs::lambda {
        xs::cache = lambda()
        xs::lambda = nil
    }
    return xs::cache
}
```

Remember that instance methods like the one above also have an access to a `this` constant that is a reference to a full instance of a type.

Ok, all is done. This is how we can initialize our newly created type:

```swift
let thunk = Lazy(() => {
    print("Calculating...")
    2 + 2
})

print(thunk.value())
print(thunk.value())
```

The code above would output:

```
Calculating...
4
4
```

As you can see the value is calculated only once.

Remember when you implement your type constructors manually you would have to manually add a support for all required operations including such methods as `len`, `toString`, etc.

Another examples involves methods with more complex behavior. Let's implement a natural number:

```swift
type Nat using {
    var num
}

static func Nat.Nat(x) {
    throw Error.InvalidType(x.getType()) when x is not Integer
    private()::num = x
}

func Nat + (other) {
    let res = match other {
        RealNat => private()::num + private(other)::num,
        Integer => private()::num + other,
        _ => throw Error.InvalidType(other.getType())
    }
    RealNat(res) when res >= 0 else res
}
```

You can see that it is possible to use `private` function to access internals of another object - but only inside a method of the same type. If you use for an object of a different type a run-time exception would be thrown.

<a name="methods"></a>
## Extending custom types

You can implement operators, instance and static functions for your types (manually written or generated):

```swift
type Foo(x) using {
    var value
}

static func Foo.Foo(x) {
    private()::value = x
}

static func Foo.fromInteger(x) {
    Foo(x)
}

func Foo.toInteger() {
    private()::value
}

func Foo.toString() {
    "Foo(" + private()::value + ")"
}
```

A static function is a function that is invoked against a type itself (and not against its instance). As a result `this` is not available inside static functions. You can think of static functions as of constructor helpers. This is how you can invoke them:

```swift
var f = Foo.fromInteger(42)
var i = f.toInteger() //returns 42
```

Also you can add an ability to invoke your types like functions by adding a special `call` method:

```swift
func Foo.call(x, y) {
    Foo(x + y)
}

//usage:
var f = Foo(1)
f = f(2, 3)
```

<a name="modules"></a>
## Types and modules

When a type is defined in a different module you can't define any new constructors for this type. However you can a support for regular functions, both instance and static. Also in a case of name clashes you can prefix a name of a type with a module alias:

```swift
import mytypes = lib/custom_types

let some = mytypes::Option.Some(42)
match some {
    mytypes::Option.Some(x) => print(x)
}
```