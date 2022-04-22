* [Overview](#overview)
* [Format specifiers](#formatSpec)
* [Operators](#operators)
* [Properties](#properties) 
* [Methods](#methods) 
* [Static methods](#static)

<a name="overview"></a>
# Overview

`Date` data type is used to represent date information without the time component.

`Date` implements standard `Comparable` mixin.

<a name="formatSpec"></a>
# Format specifiers

`Date` supports formatting to a string (using a [ToString](#toString) method) and can be deserialized from a string representation (using [Parse](#parse) method). The following format specifiers are used by both of these methods:

|Format specifier|Description|
|----------------|-----------|
|`"y"`|The year, from 0 to 99.
|`"yy"`|The year, from 00 to 99.
|`"yyy"`|The year, with a minimum of three digits.
|`"yyyy"`|The year as a four-digit number.
|`"yyyyy"`|The year as a five-digit number.
|`"M"`|The month, from 1 through 12.
|`"MM"`|The month, from 01 through 12.
|`"MMM"`|The abbreviated name of the month.
|`"MMMM"`|The full name of the month.
|`"d"`|The day of the month, from 1 through 31.
|`"dd"`|The day of the month, from 01 through 31.
|`"ddd"`|The abbreviated name of the day of the week.
|`"dddd"`|The full name of the day of the week.
|`\`|Escape character.

Examples:

For a value of `Date(year: 2012, month: 12, day: 31)` the following values are produces based on different format strings:

* `yyyy-MM-dd`: `"2012-12-31"`
* `31/12/12` `"dd/MM/yy"`
* `MM\+dd\+yyyy`: `"12+31+2012"`

<a name="operators"></a>
# Operators

`Date` supports the following standard operators:
* `==` (equals): performs structural comparison
* `!=` (not equals): performs structural comparison
* `>` (greater): performs structural comparison
* `>=` (greater or equals): performs structural comparison
* `<` (lesser): performs structural comparison
* `<=` (lesser or equals): performs structural comparison
* `!` (not): always returns `true`
* `as` (casting): supports casting to `Integer`, returns a number of days that represent the value of the current instance

<a name="#properties"></a>
# Properties


<a name="day"></a>
## Day

```swift
Day
```

Gets the day component represented by the instance.

<a name="month"></a>
## Month

```swift
Month
```

Gets the month component represented by the instance.

<a name="year"></a>
## Year

```swift
Year
```

Get the year component represented by the instance.

<a name="dayOfWeek"></a>
## DayOfWeek

```swift
DayOfWeek
```

A string representing a day of week for this instance of `DateTime`. One of the standard values such as `"Sunday"`, `"Monday"`, etc.

<a name="dayOfYear"></a>
## DayOfYear
```swift
DayOfYear
```
Gets the day of the year represented by this instance.

<a name="#methods"></a>
# Methods

<a name="toString"></a>
## ToString

```swift
ToString(format = nil)
```

Formats an instance of `Date` to a string. An optional `format` parameter is used to specify a specific format for the string representation. Please see [format specifiers](formatSpec) for more information about `format` parameter. If `format` is not specified a default format `yyyy-MM-dd` is used.

<a name="addDays"></a>
## AddDays
```swift
AddDays(value)
```
Adds an integral number of days to this instance, returns a new instance of `Date` type.

<a name="addMonths"></a>
## AddMonths
```swift
AddMonths(value)
```
Adds an integral number of months to this instance, returns a new instance of `Date` type.

<a name="addMonths"></a>
## AddYears
```swift
AddYears(value)
```
Adds an integral number of years to this instance, returns a new instance of `Date` type.

<a name="static"></a>
# Static methods

<a name="time"></a>
## Date

```swift
Date(year, month, day)
//or Date.Date(year, month, day)
```

Creates a new instance of `Date` type, e.g.:

```swift
let d = Date(year: 2012, month: 12, day: 31)
```

<a name="min"></a>
## Min

```swift
Min()
```

Returns the minumum value of `Date`.

<a name="max"></a>
## Min

```swift
Max()
```

Returns the maximum value of `Date`.

<a name="default"></a>
## Default

```swift
Default()
```

Returns the default value of `Date`.

<a name="parse"></a>
## Parse

```swift
Parse(input, format = nil)
```

Parses a given string into a new instance of `Date` type. For more information about optional `format` parameter please read about [format specifiers](#formatSpec).