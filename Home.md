![](https://img.shields.io/badge/version-168-blue.svg)

Welcome to the Dyalect wiki! This wiki contains Dy programming language and standard library reference.

# Language reference
* ## Tools
    * [Dyalect console](Dyalect-console) - how to use Dyalect command line interface
    * [Embedding](Embedding) - embedding Dyalect into a .NET application
* ## Basics
    * **[Language overview](Language-overview)** - a brief overview of basic language concepts and a good place to start
    * [Compiler directives](Compiler-directives) - control compilation process through compiler directives
    * [Variables](Variables) - everything about variables including a discussion on laziness
    * [Control flow](Control-flow) - all control flow constructs such as cycles, conditional operators, etc.
    * [Standard operators](Standard-operators) - standard operators that can be overloaded
    * [Standard functions](Standard-functions) - built-in functions that do not require you to import any modules
    * [Standard methods](Standard-methods) - method that are universally supported by all Dyalect types
* ## Basic types
    * [Nil](Nil) - a `nil` (`null` replacement) data type
    * [Bool](Bool) - booleans (`true` or `false`)
    * [Integer](Integer) - 64-bit integers
    * [Float](Float) - 64-bit floating point numbers
    * [String](String) - immutable unicode strings
    * [Char](Char) - unicode characters
    * [TypeInfo](TypeInfo) - a data type to represent type information
* ## More complex types
    * [Tuple](Tuple) - fixed size arrays with immutability
    * [Array](Array) - dynamic arrays
    * [Dictionary](Dictionary) - a collection of key and value pairs
    * [Set](Set) - a collection of unique values
    * [Function](Functions) - a complete discussion about functions, including lambdas, methods and properties
    * [Iterator](Iterators) - a discussion about iterators (also called generators)
    * [Error](Error) - a data type to represent errors
* ## Advanced concepts
    * [Ranges](Ranges) - a discussion about ranges which can be used to generate iterators
    * [Pattern matching](Pattern-matching) - a complete discussion about pattern matching with a list of all supported patterns
    * [Exception handling](Exception-handling) - exception handling and generation constructs and strategies
    * [Modules](Modules) - modules as a translation unit and as a data type
    * [Custom types](Custom-types) - how to create and extend types in Dyalect

# Standard library reference

* ## Module `core`
    * [Overview](Library.Core)
    * [Console](Library.Core.Console) - implements console related methods and properties
    * [Guid](Library.Core.Guid) - a 128-bit global unique identifier
    * [Result](Library.Core.Result) - a type to represent a result of operation which can be a success or a failure
    * [ByteArray](Library.Core.ByteArray) - a representation of a sequence of bytes
    * [StringBuilder](Library.Core.StringBuilder) - a type for effecient string manipulation
    * [Regex](Library.Core.Regex) - a type that adds a support for regular expressions
