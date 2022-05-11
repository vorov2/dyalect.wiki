* [Overview](#overview)
* [Format specifiers](#formatSpec)
* [Operators](#operators)
* [Properties](#properties) 
* [Methods](#methods) 
* [Static properties](#static_properties)
* [Static methods](#static)

<a name="overview"></a>
# Overview

`TimeDelta` data type is used to represent time interval in ticks, milliseconds, seconds, minutes, hours or days. It is similar to `TimeSpan` data type from .NET, but it is not built on the top of it and is different in some aspects. For example, `TimeDelta` doesn't accepts negative values as constructor arguments, e.g. negative hours, minutes, etc., however you can negate the whole instance of `TimeDelta`. [Formatting](#formatSpec) to a string is also different.

This type supports the following mixins: [`Show`](Mixins#show), [`Equatable`](Mixins#equatable), [`Order`](Mixins#order).

<a name="formatSpec"></a>
# Format specifiers

`TimeDelta` supports formatting to a string (using a [ToString](#toString) method) and can be deserialized from a string representation (using [Parse](#parse) method). The following format specifiers are used by both of these methods:

|Format specifier|Description|
|----------------|-----------|
|`"+"`|A sign of the time interval, either `"+"` or `"-"`.
|`"d"`|The number of whole days in the time interval.
|`"dd"`|The number of whole days in the time interval, padded with leading zeros as needed.
|`"h"`|The hour, using a 12-hour clock from 0 to 11.
|`"hh"`|The hour, using a 12-hour clock from 00 to 11.
|`"H"`|The hour, using a 24-hour clock from 0 to 23.
|`"HH"`|The hour, using a 24-hour clock from 00 to 23.
|`"m"`|The number of whole minutes in the time interval that aren't included as part of hours or days. Single-digit minutes don't have a leading zero.
|`"mm"`|The number of whole minutes in the time interval that aren't included as part of hours or days. Single-digit minutes have a leading zero.
|`"s"`|The number of whole seconds in the time interval that aren't included as part of hours, days, or minutes. Single-digit seconds don't have a leading zero.
|`"ss"`|The number of whole seconds in the time interval that aren't included as part of hours, days, or minutes. Single-digit seconds have a leading zero.
|`"f"`|The tenths of a second in a time interval.
|`"ff"`|The hundredths of a second in a time interval.
|`"fff"`|The milliseconds in a time interval.
|`"ffff"`|The ten-thousandths of a second in a time interval.
|`"fffff"`|The hundred-thousandths of a second in a time interval.
|`"ffffff"`|The millionths of a second in a time interval.
|`"fffffff"`|The ten-millionths of a second in a time interval.
|`'string'`|Literal string delimiter.
|`\`|Escape character.

Examples:

For a value of `TimeDelta(days: 0, hours: 13, minutes: 23, seconds: 0)` the following values are produces based on different format strings:

* `hh:mm:ss`: `"13:23:00"`
* `+d.hh:mm:ss.fffffff` `"+0.13:23:00.0"`
* `hh\+mm\+ss`: `"13+23+00"`

<a name="operators"></a>
# Operators

`TimeDelta` supports the following standard operators:
* `+` (add): adds two instances of `TimeDelta`, the result is a new instance of `TimeDelta`
* `-` (subtract): subtracts two instances of `TimeDelta`, the result is a new instance of `TimeDelta`; this operator can raise `@Overflow` exception if the result is less than zero
* `-` (negate): negates an insance of `TimeDelta` by changing its sign to an opposite. Negation is an idiomatic way to present negative time intervals, e.g. `-TimeDelta(hours: 3, minutes: 30)`.
* `==` (equals): performs structural comparison
* `!=` (not equals): performs structural comparison
* `>` (greater): performs structural comparison
* `>=` (greater or equals): performs structural comparison
* `<` (lesser): performs structural comparison
* `<=` (lesser or equals): performs structural comparison
* `!` (not): always returns `false`
* `as` (casting): supports casting to `Integer`, returns a number of ticks that represent the value of the current instance

<a name="#properties"></a>
# Properties

<a name="days"></a>
## Days

```swift
Days
```

Returns the number of days.
<a name="hours"></a>
## Hours

```swift
Hours
```

Returns the number of hours.
<a name="minutes"></a>
## Minutes

```swift
Minutes
```

Returns the number of minutes.
<a name="seconds"></a>
## Seconds

```swift
Seconds
```

Returns the number of seconds.
<a name="milliseconds"></a>
## Milliseconds

```swift
Milliseconds
```

Returns the number of milliseconds.
<a name="ticks"></a>
## Ticks

```swift
Ticks
```

Returns the number of ticks.

<a name="totalTicks"></a>
## TotalTicks
```swift
TotalTicks
```

Returns the total number of ticks that represent this instance.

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

Formats an instance of `TimeDelta` to a string. An optional `format` parameter is used to specify a specific format for the string representation. Please see [format specifiers](formatSpec) for more information about `format` parameter. If `format` is not specified a default format `+d.HH:mm:ss.fffffff` is used.

<a name="negate"></a>
## Negate
```swift
Negate()
```

Negates an instance of `TimeDelta` and returns a new instance. This method is similar to negate negation operator, e.g. `-[TimeDelta]` is an equivalent of `[TimeDelta].Negate()`.

<a name="static_properties"></a>
# Static properties


<a name="min"></a>
## Min

```swift
TimeDelta.Min
```

Returns the minumum value of `TimeDelta`.

<a name="max"></a>
## Min

```swift
TimeDelta.Max
```

Returns the maximum value of `TimeDelta`.

<a name="default"></a>
## Default

```swift
TimeDelta.Default
```

Returns the default value of `TimeDelta`.

<a name="static"></a>
# Static methods

<a name="timeDelta"></a>
## TimeDelta

```swift
TimeDelta(days = 0, hours = 0, minutes = 0, seconds = 0,
    milliseconds = 0, ticks = 0)
//or TimeDelta.TimeDelta(...)
```

Creates a new instance of `TimeDelta` type, e.g.:

```swift
let td = TimeDelta(days: 124)
```

<a name="fromTicks"></a>
## FromTicks
```swift
TimeDelta.FromTicks(value)
```

Creates an instance of `TimeDelta` from the total number of ticks.

<a name="parse"></a>
## Parse

```swift
Parse(input, format = nil)
```

Parses a given string into a new instance of `TimeDelta` type. For more information about optional `format` parameter please read about [format specifiers](#formatSpec).