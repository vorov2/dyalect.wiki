* [Overview](#overview)
* [Interactive mode](#imode)
* [Command line mode](#switches)

<a name="overview"></a>
# Overview

Dyalect console (or `dya`) is a cross-platform command line utility
that can be used as an interactive environment and as an interface
to Dyalect compiler/interpreter. Dya supports command line switches
and commands which can be executed directly in an interactive
environment.

When you lunch Dya without arguments it starts in an interactive 
mode and you can write your program step by step:

```
dy>var x = 2

dy>var y = 3

dy>x + y
5 :: Integer
```

Dya can restore its state after compilation or runtime errors:

```
dy>x / z
<stdio>(1,5): Error Dy203: Variable "z" is not declared.

dy>var z = 0

dy>x / z
Runtime exception Dy607: Division by zero.
Stack trace:
        at <global> in <stdio>, line 1, column 3

dy>x * z
0 :: Integer
```

<a name="imode"></a>
# Interactive mode

Interactive mode supports the following commands:

|Command            | Description |
|-------------------|-------------|
|#bye, #exit        | Exits program.
|#cls, #clear       | Clears the console window.
|#reset             | Resets interactive session.
|#help              | Displays a help screen.
|#dir               | Prints current active directory.
|#options           | Prints current Dya settings.
|#dump              | Dumps globals variables and prints them to console.
|#eval              | Evaluates a given file in a current interactive session.


<a name="switches"></a>
# Command line mode

The primary usage for command line mode is to execute a given Dyalect
file. For example:

```
dya "c:\myfiles\source.dy"
```

Command line mode support the following switches:

|Switch        | Description |
|--------------|--------------|
|[default]     | A full path to the .dy file which should be executed, tested or compiled (or to the directory with script files). Several files or directories can be specified.
|-out          | Specifies an output directory (for a compiled file)
|-c, -compile  | Compiles all provided files. By default an object file is placed in the same directory as compiled file (with a `.dyo` extension). In order to change an output directory, use `-out` switch.
|-debug        | Compile in a debug mode.
|-nopt         | Disable all compiler optimizations.
|-ignore       | Ignore specific warnings (works for both compiler and linker). You can specify this switch multiple times, e.g.: `-ignore 301` `-ignore 302`.
|-nowarnlinker | Do not generate warnings by linker.
|-nolang       | Do not import `lang` module that includes basic primitives and operations.
|-path         | A path where linker would look for referenced modules. You can specify this switch multiple times.
|-nologo       | Do not show logo.
|-time         | Measure execution time.
|-test         | Run unit tests from a file (or files if a path to a directory is specified). Usage: `dya [path to a file or directory] -test`.
|-onlyfailed   | Report only about failed tests.
|-testresults  | Specifies a file to save test results. If file is not specified test results are only printed to console.
|-i            | Stay in an interactive mode after executing a file.

All command line switches can be specified via `config.json` file that sits
in the same directory as Dya. For example, instead of lunching Dya like so:

```
dya -debug -nopt
```

You can create the following `config.json` file:

```json
{
    "debug": true,
    "nopt": true
}
```

and simply lunch Dya without any arguments.