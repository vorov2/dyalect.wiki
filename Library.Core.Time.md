* [Overview](#overview)
* [Format specifiers](#formatSpec)
* [Operators](#operators)
* [Properties](#properties) 
* [Methods](#methods) 
* [Static properties](#static_properties)
* [Static methods](#static)

<a name="overview"></a>
# Overview

`Time` data type is used to represent time in range from `00:00` to `23:59`. It is useful when you need to store or to operate with time only information without the need to take into account date related data.

This type type is pretty similar to `TimeDelta` and share with it a lot of common operators, properties and behaviors, however these types are used for different purposes and shouldn't be confused with each other. `Time` is a time on a clock, it is always positive and used to represent a pretty limited range of values. `TimeDelta` is a time interval or a time difference which can be both positive and negative and is measured in virtually unlimited number of _days_.

This type supports the following mixins: [`Show`](Mixins#show), [`Equatable`](Mixins#equatable), [`Order`](Mixins#order).

<a name="formatSpec"></a>
# Format specifiers

`Time` supports formatting to a string (using a [ToString](#toString) method) and can be deserialized from a string representation (using [Parse](#parse) method). The following format specifiers are used by both of these methods:

|Format specifier|Description|
|----------------|-----------|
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

For a value of `Time(hours: 13, minutes: 23, seconds: 0)` the following values are produces based on different format strings:

* `HH:mm:ss`: `"13:23:00"`
* `+d.HH:mm:ss.fffffff` `"13:23:00.0"`
* `HH\+mm\+ss`: `"13+23+00"`

<a name="operators"></a>
# Operators

`Time` supports the following standard operators:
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

<a name="hours"></a>
## Hour

```swift
Hour
```

Returns the number of hours.
<a name="minutes"></a>
## Minute

```swift
Minute
```

Returns the number of minutes.
<a name="seconds"></a>
## Second

```swift
Second
```

Returns the number of seconds.
<a name="milliseconds"></a>
## Millisecond

```swift
Millisecond
```

Returns the  of milliseconds.
<a name="ticks"></a>
## Tick

```swift
Tick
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

Formats an instance of `Time` to a string. An optional `format` parameter is used to specify a specific format for the string representation. Please see [format specifiers](formatSpec) for more information about `format` parameter. If `format` is not specified a default format `HH:mm:ss.fffffff` is used.

<a name="static_properties"></a>
# Static properties


<a name="min"></a>
## Min

```swift
Time.Min
```

Returns the minumum value of `Time`.

<a name="max"></a>
## Min

```swift
Time.Max
```

Returns the maximum value of `Time`.

<a name="default"></a>
## Default

```swift
Time.Default
```

Returns the default value of `Time`.

<a name="static"></a>
# Static methods

<a name="time"></a>
## Time

```swift
Time(hour = 0, minute = 0, second = 0, millisecond = 0, tick = 0)
//or Time.Time(...)
```

Creates a new instance of `Time` type, e.g.:

```swift
let t = Time(hour: 124)
```

<a name="fromTicks"></a>
## FromTicks
```swift
Time.FromTicks(value)
```

Creates an instance of `Time` from the total number of ticks.

<a name="parse"></a>
## Parse

```swift
Time.Parse(input, format = nil)
```

Parses a given string into a new instance of `Time` type. For more information about optional `format` parameter please read about [format specifiers](#formatSpec).