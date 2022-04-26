* [Overview](#overview)
* [Static methods](#static)

<a name="overview"></a>
# Overview

`Calendar` data type contains useful routines to query information about dates.

<a name="static"></a>
# Static methods

<a name="parseDateTime"></a>
## ParseDateTime

```swift
Calendar.ParseDateTIme(input, format)
```

Takes an `input` string and parses it using a provided [format](Library.Core.LocalDateTime#formatSpec). If an input string (and format) contain time zone offset information this method returns an instance of [`LocalDateTime`](Library.Core.LocalDateTime), otherwise it returns regular [`DateTime`](Library.Core.DateTime).

<a name="daysInMonth"></a>
## DaysInMonth

```swift
Calendar.DaysInMonth(year, month)
```

Returns a number of days in a given `month`.

<a name="daysInYear"></a>
## DaysInYear

```swift
Calendar.DaysInYear(year)
```

Returns a number of days in a given `year`.

<a name="isLeapYear"></a>
## IsLeapYear

```swift
Calendar.IsLeapYear(year)
```

Returns `true` if a given `year` is a leap year.

<a name="firstDayOfMonth"></a>
## FirstDayOfMonth

```swift
Calendar.FirstDayOfMonth(value)
```

Takes a date as a `value` parameter (both `DateTime` and `LocalDateTime` are accepted) and returns a new date with a `Day` component set to `1`. All other components including time and time zone offset (for `LocalDateTime`) are preserved.

<a name="lastDayOfMonth"></a>
## LastDayOfMonth

```swift
Calendar.LastDayOfMonth(value)
```

Takes a date as a `value` parameter (both `DateTime` and `LocalDateTime` are accepted) and returns a new date with a `Day` component set to the last day of a month. All other components including time and time zone offset (for `LocalDateTime`) are preserved.
