* [Overview](#overview)
* [Operators](#operators)
* [Methods](#methods)

<a name="overview"></a>
## Overview

64-but singled floating point number. Supports scientific notation:

```
dy>12.2
12.2 :: Float

dy>1.2e-16
1.2E-16 :: Float
```

The maximum value is `1,7976931348623157E+308` (quite a lot of zeros, right?). The minimum is `-1,7976931348623157E+308`.

<a name="operators"></a>
## Operators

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
## Methods

Float supports the following standard methods:

* `toString()`: returns a string representation of a number