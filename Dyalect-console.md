* [Overview](#overview)
* [Interactive mode](#imode)
    * [Commands](#commands)
    * [Multiple line mode](#multiline)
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

<a name="commands"></a>
## Commands

Interactive mode supports the following commands:

|Command            | Description |
|-------------------|-------------|
|#bye, #exit        | Exits program.
|#cls, #clear       | Clears the console window.
|#reset             | Resets interactive session.
|#help              | Displays a help screen.
|#dir               | Shows (if invoked without argument) or sets current working directory.
|#options           | Prints current Dya settings.
|#dump              | Dumps globals variables and prints them to console.
|#eval              | Evaluates a given file in a current interactive session.
|#il                | Generates IL (intermediate assembly) for all code in the current session.

<a name="multiline"></a>
## Multiple line mode
Dyalect console allows you enter code in multiple lines in interactive mode:

```
dy>func fib(n) {
-->    n < 2 ? n : fib(n - 1) + fib(n - 2)
-->}
fib(n) :: Function
```

The logic is as follows: it consumes your input line by line expecting a syntactically correct program. If a program is incorrect Dya assumes that the input is not yet complete. It will switch to multiline mode indicated by `-->` prompt and continue to build source code from input lines until it is able to parse the whole input correctly or until an empty line is met.

For example here we have a typo in a function declaration:

```
dy>fun fib(n) {
-->
```

Dya will to stay in multiline mode until you submit an empty input:

```
dy>fun fib(n) {
-->
<stdio>(1,5): Error D002: Expected token ";".
```

<a name="switches"></a>
# Command line mode

The primary usage for command line mode is to execute a given Dyalect
file. For example:

```
dya "c:\myfiles\source.dy"
```

Command line mode supports the following switches:

|Switch        | Description |
|--------------|--------------|
|[default]     | A full path to the .dy file which should be executed, tested or compiled (or to the directory with script files). Several files or directories can be specified.
|-out          | Specifies an output directory (for a compiled file)
|-c, -compile  | Compiles all provided files. By default an object file is placed in the same directory as compiled file (with a `.dyo` extension). In order to change an output directory, use `-out` switch.
|-il           | Compiles all provided files and outputs IL (intermediate assembly). If an output directory (-out switch) is given IL is saved to files, otherwise - printed to standard output.
|-debug        | Compile in a debug mode.
|-nopt         | Disable all compiler optimizations.
|-ignore       | Ignore specific warnings (works for both compiler and linker). You can specify this switch multiple times, e.g.: `-ignore 301` `-ignore 302`.
|-nowarnlinker | Do not generate warnings by linker.
|-nolang       | Do not import `lang` module that includes basic primitives and operations.
|-path         | A path where linker would look for referenced modules. You can specify this switch multiple times.
|-linklog      | Specifies a file where linker would log information loading of modules and assemblies. If a file is not specified logging is not performed. This settings seriously affects performance.
|-nologo       | Do not show logo.
|-time         | Measure execution time.
|-test         | Run unit tests from a file (or files if a path to a directory is specified). Usage: `dya [path to a file or directory] -test`.
|-onlyfailed   | Report only about failed tests (the default behavior is to report about all executed tests).
|-testresults  | Specifies a file to save test results. If file is not specified test results are only printed to console. Test results are always generated in a full mode even if `-onlyfailed` switch is set to `true`.
|-useMarkdown  | Generate test results in Markdown format. This setting is only applied when test results are save to a file specified by `-testresults` settings. 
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

and simply lunch Dya without any arguments. Dya processed both `config.json` and command line arguments, command line arguments override the settings from `config.json`.