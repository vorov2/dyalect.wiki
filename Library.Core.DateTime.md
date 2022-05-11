* [Overview](#overview)
* [Format specifiers](#formatSpec)
* [Operators](#operators)
* [Properties](#properties) 
* [Methods](#methods) 
* [Static properties](#static_properties)
* [Static methods](#static)

<a name="overview"></a>
# Overview

`DateTime` data type is used to represent date and time. It is similar to `DateTime` data type from .NET and but has some important differences.

`DateTime` in Dyalect always stores date and time in UTC format. There is another data type, [LocalDateTime](Library.Core.LocalDateTime), that can be used to store date and time with a specified time zone offset. Therefore all parsing of a `DateTime` to string is always performed with an explicit format specifier, while serialization to string uses by default format `"yyyy-MM-dd HH\\:mm\\:ss.fffffff"`.

This type supports the following mixins: [`Show`](Mixins#show), [`Equatable`](Mixins#equatable), [`Order`](Mixins#order).

<a name="formatSpec"></a>
# Format specifiers

`DateTime` supports formatting to a string (using a [ToString](toString) method) and can be deserialized from a string representation (using [Parse](parse) method). The following format specifiers are used by both of these methods:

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
|`"h"`|The hour, using a 12-hour clock from 1 to 12.
|`"hh"`|The hour, using a 12-hour clock from 01 to 12.
|`"H"`|The hour, using a 24-hour clock from 0 to 23.
|`"HH"`|The hour, using a 24-hour clock from 00 to 23.
|`"m"`|The minute, from 0 through 59.
|`"mm"`|The minute, from 00 through 59.
|`"s"`|The second, from 0 through 59.
|`"ss"`|The second, from 00 through 59.
|`"f"`|The tenths of a second in a date and time value.
|`"ff"`|The hundredths of a second in a date and time value.
|`"t"`|The first character of the AM/PM designator.
|`"tt"`|The AM/PM designator.
|`"fff"`|The milliseconds in a date and time value.
|`"ffff"`|The ten thousandths of a second in a date and time value.
|`"fffff"`|The hundred thousandths of a second in a date and time value.
|`"ffffff"`|The millionths of a second in a date and time value.
|`"fffffff"`|The ten millionths of a second in a date and time value.
|`'string'`|Literal string delimiter.
|`"\"`|Escape character.

<a name="operators"></a>
# Operators

`DateTime` support the following standard operators:
* `+` (add): adds an instance of `TimeDelta` to the current instance of `DateTime`, the result is a new instance of `DateTime`; this operator can raise `@InvalidValue` and `@InvalidType` exceptions
* `-` (subtract): subtracts either an instance of `TimeDelta` or `DateTime` from the current instance of `DateTime`, the result is a new instance of `TimeDelta` or `DateTime`; this operator can raise `@InvalidValue` and `@InvalidType` exceptions
* `==` (equals): performs structural comparison
* `!=` (not equals): performs structural comparison
* `>` (greater): performs structural comparison, can raise `@InvalidType` exception if any of operands is not `DateTime`
* `>=` (greater or equals): performs structural comparison, can raise `@InvalidType` exception if any of operands is not `DateTime`
* `<` (lesser): performs structural comparison, can raise `@InvalidType` exception if any of operands is not `DateTime`
* `<=` (lesser or equals): performs structural comparison, can raise `@InvalidType` exception if any of operands is not `DateTime`
* `!` (not): always returns `false`
* `as` (casting): supports casting to `Integer` (returns a number of ticks that represent the value of the current instance), to [`Date`](Library.Core.Date) and to [`Time`](Library.Core.Time).


<a name="#properties"></a>
# Properties

<a name="totalTicks"></a>
## TotalTicks

```swift
TotalTicks
```
Gets the number of ticks that represent the date and time of the instance.

<a name="tick"></a>
## Tick
```swift
Tick
```
Get the tick component represented by the instance.

<a name="millisecond"></a>
## Millisecond

```swift
Millisecond
```

Get the millisecond component represented by the instance.

<a name="second"></a>
## Second

```swift
Second
```

Get the second component represented by the instance.

<a name="minute"></a>
## Minute

```swift
Minute
```

Get the minute component represented by the instance.

<a name="hour"></a>
## Hour

```swift
Hour
```

Get the hour component represented by the instance.

<a name="day"></a>
## Day

```swift
Day
```

Get the day component represented by the instance.

<a name="month"></a>
## Month

```swift
Month
```

Get the month component represented by the instance.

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

<a name="date"></a>
## Date
```swift
Date
```
Returns the date component (an instance of [`Date`](Library.Core.Date)) of the instance.

<a name="time"></a>
## Time
```swift
Time
```
Returns the time component (an instance of [`Time`](Library.Core.Time)) of the instance.

<a name="#methods"></a>
# Methods

<a name="clone"></a>
## Clone

```swift
Clone()
```

Works as an identity function. See article about [`Object`](Object#clone) for more details.

<a name="has"></a>
## Has

```swift
Has(member)
```

`Has` checks if a given object has a specified instance member - a method, property or an operator. See article about [`Object`](Object#has) for more details.

<a name="getType"></a>
## GetType
```swift
GetType()
```
Returns an instance of `TypeInfo` with type information.

<a name="toString"></a>
## ToString

```swift
ToString(format = nil)
```

Formats an instance to a string. An optional `format` parameter is used to specify a specific format for the string representation. Please see [format specifiers](formatSpec) for more information about `format` parameter. If `format` is not specified an ISO format `"yyyy-MM-ddTHH\\:mm\\:ss.fffffff"` is used:

```swift
let dt = DateTime(year: 2012, month: 3, day: 21,
    hour: 15, minute: 33, second: 59)
dt.ToString() //Evaluates to: "2012-03-21T15:33:59.0000000"
```

<a name="add"></a>
## Add

```swift
Add(years = 0, months = 0, days = 0, hours = 0, minutes = 0,
    seconds = 0, milliseconds = 0, ticks = 0)
```

Returns a new instance that adds the specified value to the value of this instance.

```swift
let dt = DateTime.Now()
dt.Add(days: 12)
```

<a name="static_properties"></a>
# Static properties

<a name="min"></a>
## Min

```swift
DateTime.Min
```

Returns a minimum value for `DateTime`.

<a name="min"></a>
## Max

```swift
DateTime.Max
```

Returns a maximum value for `DateTime`.

<a name="default"></a>
## Default

```swift
DateTime.Default
```

Returns a default value of `DateTime`, the same value as `DateTime.Min`.

<a name="static"></a>
# Static methods

<a name="dateTime"></a>
## DateTime

```swift
DateTime(year, month, day, hour = 0,
    minute = 0, second = 0, millisecond = 0)
//or DateTime.DateTime(...)
```

Initializes a new instance of `DateTime` using specified values, e.g.:

```swift
let dt = DateTime(year: 1998, month: 2, day: 28)
```

`DateTime` is always created in UTC.

<a name="now"></a>
## Now

```swift
DateTime.Now()
```

Returns current date and time in UTC (similar to `UtcNow` from .NET).

<a name="fromTicks"></a>
## FromTicks

```swift
DateTime.FromTicks(value)
```

Creates a new instance of `DateTime` using a specified number of ticks.

<a name="parse"></a>
## Parse

```swift
DateTime.Parse(input, format)
```

Parses an `input` string into a new instance of `DateTime` using a specified `format`. For more information about `format` parameter please read about [format specifiers](#formatSpec).