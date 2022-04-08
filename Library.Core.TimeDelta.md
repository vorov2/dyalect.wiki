* [Overview](#overview)
* [Format specifiers](#formatSpec)
* [Operators](#operators)
* [Properties](#properties) 
* [Methods](#methods) 
* [Static methods](#static)

<a name="overview"></a>
# Overview

`TimeDelta` data type is used to represent time interval in ticks, milliseconds, seconds, minutes, hours or days. It is similar to `TimeSpan` data type from .NET and is built on the top of it.

<a name="formatSpec"></a>
# Format specifiers

`TimeDelta` supports formatting to a string (using a [ToString](toString) method) and can be deserialized from a string representation (using [Parse](parse) method). The following format specifiers are used by both of these methods:

|Format specifier|Description|
|----------------|-----------|
|`"d"`|The number of whole days in the time interval.
|`"dd"`|The number of whole days in the time interval, padded with leading zeros as needed.
|`"h"`|The number of whole hours in the time interval that aren't counted as part of days. Single-digit hours don't have a leading zero.
|`"hh"`|The number of whole hours in the time interval that aren't counted as part of days. Single-digit hours have a leading zero.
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
|`"fffffff"`|The ten-millionths of a second (or the fractional _ticks_) in a time interval.
|`"F"`|The tenths of a second in a time interval. Nothing is displayed if the digit is zero.
|`"FF"`|The hundredths of a second in a time interval. Any fractional trailing zeros or two zero digits aren't included.
|`"FFF"`|The milliseconds in a time interval. Any fractional trailing zeros aren't included.
|`"FFFF"`|The ten-thousandths of a second in a time interval. Any fractional trailing zeros aren't included.
|`"FFFFF"`|The hundred-thousandths of a second in a time interval. Any fractional trailing zeros aren't included.
|`"FFFFFF"`|The millionths of a second in a time interval. Any fractional trailing zeros aren't displayed.
|`"FFFFFFF"`|The ten-millions of a second in a time interval. Any fractional trailing zeros or seven zeros aren't displayed.
|`'string'`|Literal string delimiter.

<a name="operators"></a>
# Operators

`Result` support the following standard operators:
* `+` (add): adds two instances of `TimeDelta`, the result is a new instance of `TimeDelta`
* `-` (subtract): subtracts two instances of `TimeDelta`, the result is a new instance of `TimeDelta`; this operator can raise `@Overflow` exception if the result is less than zero
* `==` (equals): performs structural comparison
* `!=` (not equals): performs structural comparison
* `>` (greater): performs structural comparison
* `>=` (greater or equals): performs structural comparison
* `<` (lesser): performs structural comparison
* `<=` (lesser or equals): performs structural comparison
* `!` (not): always returns `true`
* `as` (casting): supports casting to `Integer`, returns a number of ticks that represent the value of the current instance

<a name="#properties"></a>
# Properties

<a name="days"></a>
## Days

```swift
Days
```

Returns the whole number of days.
<a name="hours"></a>
## Hours

```swift
Hours
```

Returns the whole number of hours.
<a name="minutes"></a>
## Minutes

```swift
Minutes
```

Returns the whole number of minutes.
<a name="seconds"></a>
## Seconds

```swift
Seconds
```

Returns the whole number of seconds.
<a name="milliseconds"></a>
## Milliseconds

```swift
Milliseconds
```

Returns the whole number of milliseconds.
<a name="ticks"></a>
## Ticks

```swift
Ticks
```

Returns the whole number of ticks.
<a name="#methods"></a>
# Methods

<a name="toString"></a>
## ToString

```swift
ToString(format = nil)
```

Formats an instance of `TimeDelta` to a string. An optional `format` parameter is used to specify a specific format for the string representation. Please see [format specifiers](formatSpec) for more information about `format` parameter.

<a name="static"></a>
# Static methods

<a name="timeDelta"></a>
## TimeDelta

```swift
TimeDelta(days = 0, hours = 0, minutes = 0,
    seconds = 0, milliseconds = 0, ticks = 0)
```

Creates a new instance of `TimeDelta` type, e.g.:

```swift
let td = TimeDelta(ticks: 124)
```

<a name="min"></a>
## Min

```swift
Min()
```

Returns the minumum value of `TimeDelta`.

<a name="max"></a>
## Min

```swift
Max()
```

Returns the maximum value of `TimeDelta`.

<a name="default"></a>
## Default

```swift
Default()
```

Returns the default value of `TimeDelta`, the results is the same as with `Min` method.

<a name="parse"></a>
## Parse

```swift
Parse(input, format = nil)
```

Parses a given string into a new instance of `TimeDelta` type. For more information about optional `format` parameter please read about [format specifiers](#formatSpec).