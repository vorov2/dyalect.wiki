* [Overview](#overview)
* [Types](#types)

<a name="overview"></a>
# Overview

A module `core` contains a collection of essential data types that extend the built-in possibilities of Dyalect programming language. 

You can import this module like so:

```swift
import core
```

<a name="types"></a>
# Types

* [Console](Library.Core.Console) - implements console related methods and properties
* [Guid](Library.Core.Guid) - a 128-bit global unique identifier
* [Result](Library.Core.Result) - a type that can be used to return values from functions when a result of an execution can be either a success or a failure
* [ByteArray](Library.Core.ByteArray) - a representation of a sequence of bytes
* [StringBuilder](Library.Core.StringBuilder) - a type for effecient string manipulation
* [Regex](Library.Core.Regex) - a type that adds a support for regular expressions
* [Date](Library.Core.Date) - a representation of date information
* [Time](Library.Core.Time) - a representation of time information
* [DateTime](Library.Core.DateTime) - a representation of a date and time information
* [LocalDateTime](Library.Core.LocalDateTime) - date and time information with time zone offset
* [TimeDelta](Library.Core.TimeDelta) - a representation of a time interval
* [Calendar](Library.Core.Calendar) - useful routines to query information about dates
