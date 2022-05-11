* [Overview](#overview)
* [Format specifiers](#formatSpec)
* [Operators](#operators)
* [Properties](#properties) 
* [Methods](#methods) 
* [Static properties](#static_properties)
* [Static methods](#static_prop)

<a name="overview"></a>
# Overviewview

`LocalDateTime` is a satellite type for [DateTime](Library.Core.DateTime) and is used to store time and data information with a time zone offset.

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
|`"z"`|Hours offset from UTC, with no leading zeros.
|`"zz"`|Hours offset from UTC, with a leading zero for a single-digit value.
|`"zzz"`|Hours and minutes offset from UTC.
|`'string'`|Literal string delimiter.
|`"\"`|Escape character.

<a name="operators"></a>
# Operators

`LocalDateTime` support the following standard operators:
* `+` (add): adds an instance of `TimeDelta` to the current instance of `LocalDateTime`, the result is a new instance of `LocalDateTime`; this operator can raise `@InvalidValue` and `@InvalidType` exceptions
* `-` (subtract): subtracts either an instance of `TimeDelta` or `LocalDateTime` from the current instance of `LocalDateTime`, the result is a new instance of `TimeDelta` or `LocalDateTime`; this operator can raise `@InvalidValue` and `@InvalidType` exceptions
* `==` (equals): performs structural comparison
* `!=` (not equals): performs structural comparison
* `>` (greater): performs structural comparison, can raise `@InvalidType` exception if any of operands is not `LocalDateTime`, can raise `@InvalidValue` exception if dates have different time zone offsets.
* `>=` (greater or equals): performs structural comparison, can raise `@InvalidType` exception if any of operands is not `LocalDateTime`, can raise `@InvalidValue` exception if dates have different time zone offsets.
* `<` (lesser): performs structural comparison, can raise `@InvalidType` exception if any of operands is not `LocalDateTime`, can raise `@InvalidValue` exception if dates have different time zone offsets.
* `<=` (lesser or equals): performs structural comparison, can raise `@InvalidType` exception if any of operands is not `LocalDateTime`, can raise `@InvalidValue` exception if dates have different time zone offsets.
* `!` (not): always returns `false`
* `as` (casting): supports casting to `Integer` (returns a number of ticks that represent the value of the current instance), to [`Date`](Library.Core.Date) and to [`Time`](Library.Core.Time).


<a name="#properties"></a>
# Properties

<a name="totalTicks"></a>
## TotalTicks

<a name="offset"></a>
## Offset

```swift
Offset
```
Returns time zone offset for this instance of `LocalDateTime` as an instance of `TimeDelta`.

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

Formats an instance to a string. An optional `format` parameter is used to specify a specific format for the string representation. Please see [format specifiers](formatSpec) for more information about `format` parameter. If `format` is not specified an ISO format `"yyyy-MM-dd HH\\:mm\\:ss.fffffffzzz"` is used:

```swift
let dt = LocalDateTime(offset: TimeDelta(hours: -3),
    year: 2012, month: 3, day: 21, hour: 15, minute: 33, second: 59)
dt.ToString() //Evaluates to: "2012-03-21T15:33:59.0000000-03:00"
```

<a name="add"></a>
## Add

```swift
Add(years = 0, months = 0, days = 0, hours = 0, minutes = 0,
    seconds = 0, milliseconds = 0, ticks = 0)
```

Returns a new instance that adds the specified value to the value of this instance.

```swift
let dt = LocalDateTime.Now()
dt.Add(days: 12)
```

<a name="static_properties"></a>
# Static properties

<a name="min"></a>
## Min

```swift
LocalDateTime.Min
```

Returns a minimum value for `LocalDateTime`.

<a name="min"></a>
## Max

```swift
LocalDateTime.Max
```

Returns a maximum value for `LocalDateTime`.

<a name="default"></a>
## Default

```swift
LocalDateTime.Default
```

Returns a default value of `LocalDateTime`, the same value as `LocalDateTime.Min`.

<a name="localOffset"></a>
## LocalOffset

```swift
LocalDateTime.LocalOffset
```

Returns a local time zone offset as an instance of `TimeDelta`.


<a name="static"></a>
# Static methods

<a name="dateTime"></a>
## LocalDateTime

```swift
LocalDateTime(year, month, day, hour = 0, minute = 0, second = 0, millisecond = 0, offset = nil)
//or LocalDateTime.LocalDateTime(...)
```

Initializes a new instance of `DateTime` using specified values, e.g.:

```swift
let dt = LocalDateTime(year: 1998, month: 2, day: 28, offset: TimeDelta(hours: 3))
```

If `offset` is not specified a [local time zone offset](#Offset) is used.

<a name="now"></a>
## Now

```swift
LocalDateTime.Now()
```

Returns current date and time with a local time zone offset.

<a name="fromTicks"></a>
## FromTicks

```swift
LocalDateTime.FromTicks(value, offset = nil)
```

Creates a new instance of `DateTime` using a specified number of ticks. If `offset` is not specified (`TimeDelta` expected) than a local time zone offset is used.

<a name="parse"></a>
## Parse

```swift
LocalDateTime.Parse(value, format)
```

Parses a given string (`value`) into a new instance of `LocalDateTime` using a specified `format`. For more information about `format` parameter please read about [format specifiers](#formatSpec). If a `value` doesn't include a time zone offset a local time zone offset is used.