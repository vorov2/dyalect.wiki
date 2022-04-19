* [Overview](#overview)
* [Static methods](#statics) 
* [Colors](#colors)
* [Keys](#keys)

<a name="overview"></a>
# Overview

`Console` is a data type with only static members that implements various console related routines. This type cannot be instantiated.

<a name="#methods"></a>
# Static methods

<a name="write"></a>
## Write

```swift
Console.Write(value, color = nil, backColor = nil)
```

Writes a `value` to a console stream, the `value` is automatically converted to a string using standard `ToString` method. Parameters `color` and `backColor` allows to set foregound and background colors which are used for text output. A color should be a string with one of the [supported values](#colors). If output is redirected these parameters are ignored.

<a name="writeLine"></a>
## WriteLine

```swift
Console.WriteLine(value, color = nil, backColor = nil)
```

Writes a `value` to a console stream and automatically appends a new line character to it. The `value` is automatically converted to a string using standard `ToString` method. Parameters `color` and `backColor` allows to set foregound and background colors which are used for text output. A color should be a string with one of the [supported values](#colors). If output is redirected these parameters are ignored.

<a name="read"></a>
## Read

```swift
Console.Read()
```

Reads a character from a console stream.

<a name="readKey"></a>
## ReadKey

```swift
Console.ReadKey(intercept = false)
```

Obtains the next character or function key pressed by the user. The `intercept` parameter determines whether to display the pressed key in the console window: `true` to not display the pressed key, otherwise, `false`.

Method returns a tuple with the following fields:

* `key`: a string with the pressed key, one of the [standard values](#keys).
* `keyChar`: unicode character
* `alt`: `true` if an `Alt` key was pressed
* `ctrl`: `true` if a `Ctrl` key was pressed
* `shift`: `true` if a `Shift` key was pressed

This method raises `@InvalidOperationException` if standard input is redirected.

<a name="readLine"></a>
## ReadLine

```swift
Console.ReadLine()
```

Reads a line from a console stream.

<a name="clear"></a>
## Clear

```swift
Console.Clear(color = nil)
```

Clears console output. A `color` parameter allows to set an optional background color. If this parameter is not specified than background color is changed to default color.

<a name="setCursorPosition"></a>
## SetCursorPosition

```swift
Console.SetCursorPosition(left, top)
```

Set cursor position to `left` and `top` values. This method can raise `@InvalidType` exception of `left` or `top` are not of type `Integer`.

<a name="getCursorPosition"></a>
## GetCursorPosition

```swift
Console.GetCursorPosition()
```

Returns a cursor position as a tuple with two fields - `left` (first) and `top` (second).

<a name="setTitle"></a>
## SetTitle

```swift
Console.SetTitle(value)
```

Sets a console title. Raises `@InvalidType` exception if `value` is not of type `String`.

<a name="setOutput"></a>
## SetOutput

```swift
Console.SetOutput(write = nil, writeLine = nil)
```

Sets an output to user provided `write` and `writeLine` functions. If both parameters are `nil` than output resets to its initial value. Raises `@InvalidType` if `write` or `writeLine` parameters are of invalid type.

<a name="setInput"></a>
## SetInput

```swift
Console.SetInput(read = nil, readLine = nil)
```

Sets an input to user provided `read` and `readLine` functions. If both parameters are `nil` input resets to its initial value. Raises `@InvalidType` if `read` or `readLine` parameters are of invalid type.


<a name="colors"></a>
# Colors

You can use colors for both foreground and background of console. Several functions such as [`WriteLine`](#writeLine) accept a special parameter that allows you to set color. Colors are passed as strings, the following colors are currently supported:

* `"Black"`
* `"DarkBlue"`
* `"DarkGreen"`
* `"DarkCyan"`
* `"DarkRed"`
* `"DarkMagenta"`
* `"DarkYellow"`
* `"Gray"`
* `"DarkGray"`
* `"Blue"`
* `"Green"`
* `"Cyan"`
* `"Red"`
* `"Magenta"`
* `"Yellow"`
* `"White"`


<a name="keys"></a>
# Keys

Method `ReadKey` can return information about the following key presses:

* `Backspace`
* `Tab`
* `Clear`
* `Enter`
* `Pause`
* `Escape`
* `Spacebar`
* `PageUp`
* `PageDown`
* `End`
* `Home`
* `LeftArrow`
* `UpArrow`
* `RightArrow`
* `DownArrow`
* `Select`
* `Print`
* `Execute`
* `PrintScreen`
* `Insert`
* `Delete`
* `Help`
* `D0`
* `D1`
* `D2`
* `D3`
* `D4`
* `D5`
* `D6`
* `D7`
* `D8`
* `D9`
* `A`
* `B`
* `C`
* `D`
* `E`
* `F`
* `G`
* `H`
* `I`
* `J`
* `K`
* `L`
* `M`
* `N`
* `O`
* `P`
* `Q`
* `R`
* `S`
* `T`
* `U`
* `V`
* `W`
* `X`
* `Y`
* `Z`
* `LeftWindows`
* `RightWindows`
* `Applications`
* `Sleep`
* `NumPad0`
* `NumPad1`
* `NumPad2`
* `NumPad3`
* `NumPad4`
* `NumPad5`
* `NumPad6`
* `NumPad7`
* `NumPad8`
* `NumPad9`
* `Multiply`
* `Add`
* `Separator`
* `Subtract`
* `Decimal`
* `Divide`
* `F1`
* `F2`
* `F3`
* `F4`
* `F5`
* `F6`
* `F7`
* `F8`
* `F9`
* `F10`
* `F11`
* `F12`
* `F13`
* `F14`
* `F15`
* `F16`
* `F17`
* `F18`
* `F19`
* `F20`
* `F21`
* `F22`
* `F23`
* `F24`
* `BrowserBack`
* `BrowserForward`
* `BrowserRefresh`
* `BrowserStop`
* `BrowserSearch`
* `BrowserFavorites`
* `BrowserHome`
* `VolumeMute`
* `VolumeDown`
* `VolumeUp`
* `MediaNext`
* `MediaPrevious`
* `MediaStop`
* `MediaPlay`
* `LaunchMail`
* `LaunchMediaSelect`
* `LaunchApp1`
* `LaunchApp2`
* `Oem1`
* `OemPlus`
* `OemComma`
* `OemMinus`
* `OemPeriod`
* `Oem2`
* `Oem3`
* `Oem4`
* `Oem5`
* `Oem6`
* `Oem7`
* `Oem8`
* `Oem102`
* `Process`
* `Packet`
* `Attention`
* `CrSel`
* `ExSel`
* `EraseEndOfFile`
* `Play`
* `Zoom`
* `NoName`
* `Pa1`
* `OemClear`