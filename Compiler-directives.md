* [Overview](#overview)
* [Directives](#directives)
    * [#warning](#warning)
    * [#optimizer](#optimizer)

<a name="overview"></a>
# Overview

Compiler directives in Dy is a concept that is close to preprocessor
directives in other languages. The major difference is that compiler
directives do not involve any dedicated source code preprocessing stage
and are in fact special statements (that should be placed on a
separate line). These statements can instruct compiler and/or affect
compiler settings dynamically.

A small sample of compiler directive:

```swift
#warning disable 301
```

Syntactically a compiler directive consists of a directive name,
starting from a hash `#` sign, following by one or more arguments, 
which can be regular Dy identifiers, strings, numbers, etc.

The statement is always terminated by a new line character (or by
an end of file).

<a name="directives"></a>
# Directives

<a name="warning"></a>
## #warning

Allows to disable/enable generation of specific warnings, or to 
generate a custom warning. Here is a list of all warnings with codes:

| Code | Description |
|------|-------------|
|300   | User warning
|301   | Deprecated function (this warning is reserved)
|302   | Match entry is unreachable
|303   | Match pattern never match

To disable a warning:

```swift
#warning disable <warning number>
```

Disables generation of a warning, starting from the current line and
either to the end of file or until an `enable` directive is met.

Example:

```swift
#warning disable 301
```

To enable a warning:

```swift
#warning enable <warning number>
```

Enables a previously disabled warning (either by `#warning disable`
directive or directly through command line). Bear in mind, that if
all warnings are disabled through a `-nowarn` switch, than this directive has no
effect.

Example:

```swift
#warning enable 301
```

## Report warning

```swift
#warning report <warning_text>
```

Generates a warning with specific text. Example:

```swift
#warning report "My warning text."

//Output:
//(1,1): Warning Dy300: My warning text.
```

## #optimizer

Disables or enables Dy optimizer. This directive can override `-nopt` (no optimization) switch.

### Enable optimization

```swift
#optimizer enable
```

### Disable optimization

```swift
#optimizer disable
```