* [Overview](#overview)
* [Format specifiers](#formatSpec)
* [Operators](#operators)
* [Properties](#properties) 
* [Methods](#methods) 
* [Static properties](#static_prop)
* [Static methods](#static)

<a name="overview"></a>
# Overview

`LocalDateTime` is a satellite type for [DateTime](Library.Core.DateTime) and is used to store time and data information with a time zone offset. 
<a name="formatSpec"></a>
# Format specifiers

`LocalDateTime` supports all format specifiers from [DateTime](Library.Core.DateTime) including the following additional specifiers:

|Format specifier|Description|
|----------------|-----------|
|`"K"`|Time zone information.
|`"z"`|Hours offset from UTC, with no leading zeros.
|`"zz"`|Hours offset from UTC, with a leading zero for a single-digit value.
|`"zzz"`|Hours and minutes offset from UTC.

<a name="operators"></a>
# Operators

`LocalDateTime` supports the [same operators](Library.Core.DateTime#operators) as regular `DateTime` with the similar behavior.

<a name="#properties"></a>
# Properties

`LocalDateTime` supports all the [same properties](Library.Core.DateTime#properties) as regular `DateTime` with the same behavior plus additional properties:

<a name="offset"></a>
## Offset

```swift
Offset
```
Returns time zone offset for this instance of `LocalDateTime` as an instance of `TimeDelta`.

<a name="#methods"></a>
# Methods

<a name="toString"></a>
## ToString

```swift
ToString(format = nil)
```

Formats an instance to a string. An optional `format` parameter is used to specify a specific format for the string representation. Please see [format specifiers](formatSpec) for more information about `format` parameter. If `format` is not specified an ISO format `"yyyy-MM-ddTHH\\:mm\\:ss.fffffffzzz"` is used:

```swift
let dt = LocalDateTime(offset: TimeDelta(hours: -3),
    year: 2012, month: 3, day: 21, hour: 15, minute: 33, second: 59)
dt.ToString() //Evaluates to: "2012-03-21T15:33:59.0000000-03:00"
```

<a name="add"></a>
## Add

```swift
Add(ticks = 0, milliseconds = 0, seconds = 0,
    minutes = 0, hours = 0, days = 0, months = 0 years = 0)
```

Returns a new instance that adds the specified value to the    value of this instance.

```swift
let dt = LocalDateTime.Now()
dt.Add(days: 12)
```

<a name="static_prop"></a>
# Static properties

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

<a name="min"></a>
## Min

```swift
LocalDateTime.Min()
```

Returns a minimum value for `DateTime` with a local time zone offset.

<a name="min"></a>
## Max

```swift
LocalDateTime.Max()
```

Returns a maximum value for `DateTime` with a local time zone offset.

<a name="default"></a>
## Default

```swift
LocalDateTime.Default()
```

Returns a default value of `DateTime`, the same value as `DateTime.Min`.

<a name="now"></a>
## Now

```swift
LocalDateTime.Now()
```

Returns current date and time with a local time zone offset.

<a name="today"></a>
## Today

```swift
LocalDateTime.Today()
```

Returns current date without time with a local time zone offset.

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

Parses a given string (`value`) into a new instance of `DateTime` using a specified `format`. For more information about `format` parameter please read about [format specifiers](#formatSpec). If a `value` doesn't include a time zone offset a local time zone offset is used.