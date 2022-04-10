* [Overview](#overview)
* [Static methods](#static)

<a name="overview"></a>
# Overview

`TimeZone` data type is used to obtain local time zone information and convert `DateTime` to local time zone.

<a name="static_properties"></a>
# Static properties

<a name="local"></a>
## Local

```swift
TimeZone.Local
```

Returns local time zone offset as [TimeDelta](Library.Core.TimeDelta).

<a name="static"></a>
# Static methods

<a name="toLocal"></a>
## ToLocalString

```swift
TimeZone.ToLocalString(value, format, offset = nil)
```

Returns a string, formatted using specified `format` (see [format specifiers for DateTime data type](Library.Core.DateTime#formatSpec) for more details) for the current time zone or using a specified `offset`.

<a name="getLocalYear"></a>
## GetLocalYear

```swift
TimeZone.GetLocalYear(value, offset = nil)
```

Take a value of type `DateTime` and returns year in the current time zone  or using `offset` explicitly specified by the parameter of type `TimeDelta`.

<a name="getLocalMonth"></a>
## GetLocalMonth

```swift
TimeZone.GetLocalMonth(value, offset = nil)
```

Take a value of type `DateTime` and returns month in the current time zone  or using `offset` explicitly specified by the parameter of type `TimeDelta`.

<a name="getLocalDay"></a>
## GetLocalDay

```swift
TimeZone.GetLocalDay(value, offset = nil)
```

Take a value of type `DateTime` and returns day in the current time zone  or using `offset` explicitly specified by the parameter of type `TimeDelta`.

<a name="getLocalTime"></a>
## GetLocalTime

```swift
TimeZone.GetLocalTime(value, offset = nil)
```

Take a value of type `DateTime` and returns time (as `TimeDelta`) in the current time zone  or using `offset` explicitly specified by the parameter of type `TimeDelta`.
