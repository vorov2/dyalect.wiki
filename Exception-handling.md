* [Overview](#overview)
* [Generating exceptions](#throw)
* [Pattern matching](#pattern_matching)
* [Standard exceptions](#exc)

<a name="overview"></a>
# Overview
Dy supports structured exception handling which is adopted by multiple programming languages including such languages as C#. Dy even uses a similar syntax:

```swift
try {
   foo() //A method that might throw an exception
} catch x {
   //Exception handling logic
}
```

If an exception is thrown by the code inside `try` block, a code inside `catch` gets executed; otherwise `catch` is skipped. Unlike C# and other C-style language Dyalect only allows a single catch block, e.g. the following wouldn't even compile:

```swift
try {
   foo() //A method that might throw an exception
} catch x {
   //Exception handling logic
} catch y {
   //Some other exception handling logic
}
```

But don't be upset! Dy offers a much more powerful capability - [pattern matching](#pattern_matching) inside `catch`.

Another interesting peculiarity of `try/catch` - it can be used in an expression context, e.g.:

```swift
let z = try {
   div(x, y)
} catch _ {
   0
}
```

See a `_` symbol instead of a variable name after the `catch` keyword? You can use it if you don't really need the value of an exception.

`try/catch` constructs can be nested. Also it is possible to generate exceptions from a `catch` block.

<a name="throw"></a>
# Generating exceptions

In order to generate exceptions you should use a `throw` statement, e.g.:

```swift
func div(x, y) {
   if y == 0 {
      throw "Divide by zero."
   }
   x / y
}
```

It is possible to use any data type as an exception object, e.g. you can throw compound values such as tuples, array, and so on. However such approach is not recommended.

Dy uses a special [Variant](Variant) data type to represent all exceptions. This type uses multiple constructors to represent different types of errors.

```swift
try {
    throw @Error()
} catch {
    UnexpectedError(x) => print(x)
}
```

Constructors for type `Variant` are dynamically generated. You can use variants to generate both standard (such as `InvalidType` or `IndexOutOfRange`) and custom exceptions. The following code outputs `"OperationName: 32"`

```swift
try {
    throw @InvalidOperation("OperationName", 32)
} catch {
    InvalidOperation(opName, arg) => print(opName + ": " + arg)
}
```

Any other custom constructor instead of `InvalidOperation` would work here as well.

You can also use a `throw` statement without an expression inside a `catch` block if you want to re-throw an exception and preserve stack trace:

```swift
[01]    func failMe() {
[02]        print("Something is going to happen...")
[03]        throw @Exception()
[04]    }
[05]    
[06]    try {
[07]        failMe()
[08]    } catch e {
[09]        print("We have caught an exception: \(e)")
[10]        throw
[11]    }
```

This code would have the following result:

```
Something is going to happen...
We have caught an exception: Variant.Exception()
Unhandled exception. Runtime exception Dy601: "Exception"
Stack trace:
        at failMe() in <...>, line 3, column 5
        at <global> in <...>, line 7, column 5
```

As you can see Dyalect have preserved the stack trace of an original exception.

<a name="pattern_matching"></a>
# Pattern matching

As it was mentioned above Dy supports pattern matching inside `catch` block. The syntax is similar to the [match expression](Pattern-matching):

```swift
try {
   foo() //A method that might throw an exception
} catch {
   @DivisionByZero => "Divizion by zero.",
   @IndexOutOfRange => "Index out of range.",
   @InvalidOperand(x) => "Operand \(x) is invalid."
}
```

You can see that there is not variable after the `catch` keyword. Basically Dy supports two variants of `catch`. A simple matches any exception:

```swift
try {
   foo() //A method that might throw an exception
} catch x { 
   //Catch would work for any exception
}
```

The one with pattern matching would automatically rethrow an exception if none of the patterns are successful. You can of course override this behavior by adding a clause that would match any exception:

```swift
try {
   foo() //A method that might throw an exception
} catch {
   @DivisionByZero => "Divizion by zero.",
   @IndexOutOfRange => "Index out of range.",
   @InvalidOperand(x) => "Operand \(x) is invalid.",
   ex => "Unknown exception: \(ex)"
}
```

<a name="exc"></a>
# Standard exceptions

As it was already mentioned Dyalect uses [variants](Variant) to represent exceptions. Here is a list of all variant constructors that are used to represent standard exceptions:

| Constructor            | Number of arguments             
|------------------------|-------------------
|ArgumentNotFound        | 0 or 2
|AssertFailed            | 0 or 1
|CollectionModified      | 0
|DivideByZero            | 0
|ExternalFunctionFailure | 0 or 2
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
|Timeout                 | 0
|ParsingFailed           | 0 or 1
|InvalidOperation        | 0
|TypeClosed              | 0 or 1
|ConstructorFailed       | 0 or 3
|IOFailed                | 0
|OverloadProhitibted     | 1