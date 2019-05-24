* [Overview](#overview)
* [Supported operators](#operators)
* [Supported methods](#methods)
* [Supported static methods](#static_methods)

<a name="overview"></a>
## Overview

64-but singled floating point number. Data type name is `Float`. Supports scientific notation:

```
dy>12.2
12.2 :: Float

dy>1.2e-16
1.2E-16 :: Float
```

The maximum value is `1,7976931348623157E+308`. The minimum is `-1,7976931348623157E+308`.

<a name="operators"></a>
## Supported operators

Float supports the following standard operators:

* `+` (add)
* `+` (unary plus)
* `-` (subtract)
* `-` (unary negation)
* `*` (multiply)
* `/` (divide)
* `%` (remainder)
* `==` (equals)
* `!=` (not equals)
* `!` (not): always returns `false` except for the value `0`.
* `>` (greater)
* `<` (lesser)
* `>=` (greater or equals)
* `<=` (lesser or equals)

<a name="methods"></a>
## Supported methods

Float supports the following standard methods:

* `clone()`: returns self.
* `toString()`: returns a string representation of a float
* `to(value)`: returns an iterator to the specified value:
  ```swift
  var xs = 2.1.to(5.1) //returns an iterator with values 2.1, 3.1, 4.1, 5.1
  ```
  This method is used to implement ranges, e.g. `[2.1..5.1]` is completely equivalent to `2.1.to(5.1)`.
* `isNaN()`: returns `true` if a value is not a number, otherwise - `false`.

<a name="static_methods"></a>
## Supported static methods

Float supports the following static methods:

* `min()`: Returns the smallest possible value of a float.
* `max()`: Returns the largest possible value of a float.
* `inf()`: Returns positive infinity.