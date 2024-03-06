* [Overview](#overview)
* [Module export list](#export)
* [Importing modules](#importing_modules)
* [Foreign modules](#foreign_modules)
* [Module as a first class value](#modules_as_first_class_values)
* [Module as a data type](#members)
    * [Operators](#operators)
    * [Methods](#methods)

<a name="overview"></a>
# Overview

Any file with code (or an object file) is called a _module_. A name of this module is therefore the same as the name of a file (excluding an extension). A module is used to separate blocks of functionality. Every program can import a module and gain an access to its public members.

Modules in Dyalect is a main vehicle for code reuse and component oriented programming. 

<a name="importing_modules"></a>
# Importing modules

You can import a module in your program using `import` directive like so:

```swift
import foo
```

A module import should always be a top level directive. Once you have imported a module you can reference its functions in the same way as local.

For example, you can a `foo.dya` file with the following code:

```swift
func doubleMe(x) {
    x + x
}
```

Once you have imported this module using the `import` directive above you can call `doubleMe` function like so:

```swift
doubleMe(21) //Evaluates to 42
```

or you can fully qualify it like so:

```swift
foo.doubleMe(21) //The same result
```

The latter approach is useful if you have a local function with the same name.

You can also give an alias to a module in the following manner:

```swift
import bar = foo
bar.doubleMe(21)
```

<a name="export"></a>
# Module export list

Export list is a list of functions and constants that are exported by a module and are available for other modules to use. By default all global functions and all global constants are included in export list, e.g.:

```swift
let pi = 3.14 //Constants are ncluded in export list

func id(x) { //Functions are included in export list
    x
}

var x = 42 //Regular variables are not included in export list
```

Variables are treated differently. Mutable variables (declared using `var` keyword) are never included in the module export list. Constants (declared using `let` keyword) are included by default.

In order to keep constants and functions away from module export list you can use a special `private` block, e.g.:

```swift
private {
    let pi = 3.14
    func id(x) {
        x
    }
}
```

As you can see from the example above `private` block works for both functions and variables.

<a name="lookup"></a>
# Module lookup

Dyalect looks for referenced modules in the following directories:

 * `ExecutingDirectory`
 * `DyalectDirectory`
 * `ExecutingDirectory`/lib
 * `DyalectDirectory`/lib
 * `%DYALECT_LIBS%`

`ExecutingDirectory` is a directory whether an executing Dyalect file is located. `DyalectDirectory` is a directory where Dyalect itself is installed.

Additionally Dyalect would read `DYALECT_LIBS` environment variable and parse out directories from it (assuming that they are separated by `;`).

It is also possible to specify a local path to the module in the following manner:

```swift
import collections/queue
```

In the example above Dyalect would look for a module `queue` in a local folder `collections`. (A name of the module would still be `queue`). In a case if you have name conflicts you can use module aliases in the following manner:

```swift
import collections/queue
import comqueue = communations/queue
```

If a module name or a directory name contains symbols other than alphanumerics, `_` (underscore) or `.` (dot) (`.`), you can put the whole name into double quotes:

```swift
import "$directory"/"$module"
```

<a name="foreign_modules"></a>
# Foreign modules

Dy can consume modules written in any .NET language and compiled into a DLL. In order to import such a module you have to specify a name of a DLL (always with a ".dll" part) in a module path, e.g.:

```swift
import libs/math.dll/math
```

In the example above Dy will load a module `math` from a DLL `math.dll` located in a directory `libs`. Remember that a `.dll` part is mandatory!

Dyalect will look for the DLL using exactly the same [lookup algorithm](#lookup) as for regular modules.

If you want to reference a module from a Dyalect standard library you can write an import in the following manner:

```swift
import Dyalect.Library.dll/math
```

However it is possible to use a shortcut like so:

```swift
import math
```

If you reference a module directly by it's name without specifying a DLL or a local folder Dyalect will try to look for this module in the standard library.

<a name="modules_as_first_class_values"></a>
# Modules as first class values

Modules in Dyalect are first class values - it means that you can treat them like any other values, pass to functions and so on.

Modules can be treated as tuples - you can use an indexer to obtain a module member, e.g.:

```swift
import foo
foo["doubleMe"](21) //Still evaluates to 42
```

The following function would work for both tuples and modules:

```swift
import foo

func run(obj, arg) {
    obj.doubleMe(arg)
}

run(foo, 21) //Still 42
var t = (doubleMe: x => x)
foo(t, 21) //Evaluates to 21
```

It is also possible to calculate a number of public members of a module using a built-in `len` method. As a result you can pattern match module like a tuple:

```swift
import foo
var x = 21

match foo {
    (doubleMe = fn,) => fn(x) //And still 42
}
```

<a name="members"></a>
# Module as a data type

This type supports the following mixins: [`Sequence`](Mixins#sequence), [`Lookup`](Mixins#lookup), [`Container`](Mixins#container), [`Show`](Mixins#show).

<a name="operators"></a>
## Operators

* `==` (equals): returns `false` for all arguments except `nil`
* `!=` (not equals): returns `true` for all arguments except `nil`
* `!` (not): always returns `true`
* `[]` (get and set): used to implement indexing and support for field access (`:`) operator
* `in` (contains)

<a name="methods"></a>
## Methods

<a name="clone"></a>
### Clone

```swift
Clone()
```

Returns a shallow copy of an object. See article about [`Object`](Object#clone) for more details.
<a name="has"></a>
### Has

```swift
Has(member)
```

`Has` checks if a given object has a specified instance member - a method, property or an operator. See article about [`Object`](Object#has) for more details.

<a name="getType"></a>
### GetType
```swift
GetType()
```
Returns an instance of `TypeInfo` with type information.

<a name="toString"></a>
### ToString
```swift
ToString()
```
Returns a string representation of this instance.

### Length
```swift
Length()
```

Returns a number of public members in a module.

### ToString
```swift
ToString()
```
Returns a string representation of an instance.

### Iterate
```swift
Iterate()
```
Creates an iterator that can be used to iterate through public module members including types.