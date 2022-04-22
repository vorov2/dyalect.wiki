* [Overview](#overview)
* [Format specifiers](#formatSpec)
* [Operators](#operators)
* [Properties](#properties) 
* [Methods](#methods) 
* [Static methods](#static)

<a name="overview"></a>
# Overview

`Time` data type is used to represent time in range from `00:00` to `23:59`. It is useful when you need to store or to operate with time only information without the need to take into account date related data.

This type type is pretty similar to `TimeDelta` and share with it a lot of common operators, properties and behaviors, however these types are used for different purposes and shouldn't be confused with each other. `Time` is a time on a clock, it is always positive and used to represent a pretty limited range of values. `TimeDelta` is a time interval or a time difference which can be both positive and negative and is measured in virtually unlimited number of _days_.

`Time` implements standard `Comparable` mixin.

<a name="formatSpec"></a>
# Format specifiers

`Time` supports formatting to a string (using a [ToString](#toString) method) and can be deserialized from a string representation (using [Parse](#parse) method). The following format specifiers are used by both of these methods:

|Format specifier|Description|
|----------------|-----------|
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
|`"fffffff"`|The ten-millionths of a second in a time interval.
|`'string'`|Literal string delimiter.
|`\`|Escape character.

Examples:

For a value of `Time(hours: 12, minutes: 23, seconds: 0)` the following values are produces based on different format strings:

* `hh:mm:ss`: `"12:23:00"`
* `+d.hh:mm:ss.fffffff` `"12:23:00.0"`
* `hh\+mm\+ss`: `"12+23+00"`

<a name="operators"></a>
# Operators

`Time` supports the following standard operators:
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

<a name="totalTicks"></a>
## TotalTicks
```swift
TotalTicks
```

Returns the total number of ticks that represent this instance.

<a name="#methods"></a>
# Methods

<a name="toString"></a>
## ToString

```swift
ToString(format = nil)
```

Formats an instance of `Time` to a string. An optional `format` parameter is used to specify a specific format for the string representation. Please see [format specifiers](formatSpec) for more information about `format` parameter. If `format` is not specified a default format `hh:mm:ss.fffffff` is used.

<a name="static"></a>
# Static methods

<a name="time"></a>
## Time

```swift
Time(hours = 0, minutes = 0, seconds = 0, milliseconds = 0)
//or Time.Time(...)
```

Creates a new instance of `Time` type, e.g.:

```swift
let t = Time(hours: 124)
```

<a name="fromTicks"></a>
## FromTicks
```swift
Time.FromTicks(value)
```

Creates an instance of `Time` from the total number of ticks.

<a name="min"></a>
## Min

```swift
Min()
```

Returns the minumum value of `Time`.

<a name="max"></a>
## Min

```swift
Max()
```

Returns the maximum value of `Time`.

<a name="default"></a>
## Default

```swift
Default()
```

Returns the default value of `Time`.

<a name="parse"></a>
## Parse

```swift
Parse(input, format = nil)
```

Parses a given string into a new instance of `Time` type. For more information about optional `format` parameter please read about [format specifiers](#formatSpec).