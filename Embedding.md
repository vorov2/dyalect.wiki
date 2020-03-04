* [Overview](#overview)

<a name="overview"></a>
## Overview

Dyalect can be easily embedded into any .NET Core application. The basis
of Dyalect is a single library with no dependencies - `Dyalect.dll`.

The simplest way to execute Dyalect code is to use `Exe` class in the following
manner:

```c#
var buffer = SourceBuffer.FromString("x + y");
var res = Exec.Eval(buffer,
    BuilderOptions.Default(), 
    new { x = 2, y = 3 }).ToObject();
Console.WriteLine(res); //Outputs: 5
```