* [Overview](#overview)
* [Static methods and properties](#statics) 

<a name="overview"></a>
# Overview

`Console` is a data type with only static members that implements various console related routines. This type cannot be instantiated.

<a name="#methods"></a>
# Static methods and properties

<a name="write"></a>
## Write

```swift
Console.Write(value)
```

Writes a `value` to a console stream, the `value` is automatically converted to a string using standard `ToString` method.

<a name="writeLine"></a>
## WriteLine

```swift
Console.WriteLine(value)
```

Writes a `value` to a console stream and automatically appends a new line character to it. The `value` is automatically converted to a string using standard `ToString` method.

<a name="read"></a>
## Read

```swift
Console.Read()
```

Reads a character from a console stream.

<a name="readLine"></a>
## ReadLine

```swift
Console.ReadLine()
```

Reads a line from a console stream.

<a name="clear"></a>
## Clear

```swift
Console.Clear()
```

Clears console output.

<a name="setCursorPosition"></a>
## SetCursorPosition

```swift
Console.SetCursorPosition(left, top)
```

Set cursor position to `left` and `top` values. This method can raise `InvalidType` exception of `left` or `top` are not of type `Integer`.

<a name="getCursorPosition"></a>
## GetCursorPosition

```swift
Console.GetCursorPosition()
```

Returns a cursor position as a tuple with two fields - `left` (first) and `top` (second).

<a name="backColor"></a>
## BackColor

```swift
Console.BackColor = [value]
[value] = Console.BackColor
```

Gets or sets background color. Color is represented as a string. The following values are allowed: `"Black"`, `"DarkBlue"`, `"DarkGreen"`, `"DarkCyan"`, `"DarkRed"`, `"DarkMagenta"`, `"DarkYellow"`, `"Gray"`, `"DarkGray"`, `"Blue"`, `"Green"`, `"Cyan"`, `"Red"`, `"Magenta"`, `"Yellow"`, `"White"`.

<a name="foreColor"></a>
## ForeColor

```swift
Console.ForeColor = [value]
[value] = Console.ForeColor
```

Gets or sets foreground color. Color is represented as a string. Colors are the same as with [BackColor](#backColor).

<a name="resetColor"></a>
## ResetColor

```swift
Console.ResetColor()
```

Resets both background and foreground colors to their initial values.

<a name="setTitle"></a>
## SetTitle

```swift
Console.SetTitle(value)
```

Sets a console title. Raises `InvalidType` exception if `value` is not of type `String`.

<a name="setOutput"></a>
## SetOutput

```swift
Console.SetOutput(write = nil, writeLine = nil)
```

Sets an output to user provided `write` and `writeLine` functions. If both parameters are `nil` than output resets to its initial value. Raises `InvalidType` if `write` or `writeLine` parameters are of invalid type.

<a name="setInput"></a>
## SetInput

```swift
Console.SetInput(read = nil, readLine = nil)
```

Sets an input to user provided `read` and `readLine` functions. If both parameters are `nil` input resets to its initial value. Raises `InvalidType` if `read` or `readLine` parameters are of invalid type.