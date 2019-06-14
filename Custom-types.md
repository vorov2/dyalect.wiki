* [Declaration and construction](#ctor)
* [Extending custom types](#methods)

<a name="ctor"></a>
## Declaration and construction

Dyalect allows to define custom types. The syntax is as simple as it can be:

```swift
type Foo
```

The declaration above creates a publicly visible type `Foo`. If you want to create a type that is not visible outside of the module, you a `private` modified:

```swift
private type Foo
```

The type `Foo` has a predefined private static method `new` which can be used as a constructor. This method accepts a single argument that is wrapped by an instantiated type:

```swift
var x = Foo.new(12)
```

By default this constructor is not visible outside of the module where type `Foo` is declarated. However it is possible to override it:

```swift
static func Foo.new(x) {
    return x
}
```

Now the `new` constructor is public and can be referenced from other modules. In order to make it private just append a `private` keyword:

```swift
private static func Foo.new(x) { ... }
```

Of course it is possible to create any number of custom constructors:

```swift
static func Foo.fromInteger(x) {
    //some conversion logic
    return Foo.new(...)
}
```

However you must manually wrap the value by calling `new`. The `new` constructor is the only one that does it automatically.

<a name="methods"></a>
## Extending custom types

By default a custom type supports a limited number of standard methods, including equality operators, inversion (`!`) operator, methods `toString`, `has`, `clone`, etc. You can override default implementations of these methods or implement new methods:

```swift
type Foo

func Foo.toString() {
    "Foo is \(this)!"
}

var f = Foo.new(42) //Using default constructor
f.toString() //Evaluates to "Foo is 42"
```

As usual, an instance of a type can be referenced using `this` keyword, however unlike standard types, `this` keyword for custom types returns an unwrapped instance of the type!

Consider extending the example above with the following:

```swift
Foo.new(true).toString() //"Foo is true"
Foo.new('c').toString() //"Foo is 'c'"
Foo.new([1,2,3]).toString() //"Foo is [1,2,3]"
```

Of course you can type check (or pattern match) in constructor methods to limit the accepted types.

In order to create private methods use `private` modified:

```swift
private func Foo.bar() { }
```

However you should remember that it is not possible to override public methods and to change a modifier, e.g. the following won't compile:

```swift
private func Foo.toString() { }
```