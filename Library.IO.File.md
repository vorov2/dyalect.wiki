* [Overview](#overview)
* [Static methods](#static)

<a name="overview"></a>
# Overview

`File` data type contains methods that can be used to perform input and output operations.


<a name="static"></a>
# Static methods

<a name="readText"></a>
## ReadText

```swift
ReadText(path, encoding = nil)
```

Reads all text from a file using a specified encoding (an integer code page is expected). If encoding is not specified `UTF-8` is used.

This method can raise `@InvalidType` exception (if `path` parameter is not string), `@InvalidValue` parameter (if code page is invalid) and `@IOFailed` parameter if something failed during an IO operation.

<a name="readLines"></a>
## ReadLines

```swift
ReadLines(path, encoding = nil)
```

Reads all text lines from a file using a specified encoding (an integer code page is expected). If encoding is not specified `UTF-8` is used. This method returns an array of lines.

This method can raise `@InvalidType` exception (if `path` parameter is not string), `@InvalidValue` parameter (if code page is invalid) and `@IOFailed` parameter if something failed during an IO operation.

<a name="writeText"></a>
## WriteText

```swift
WriteText(path, value, encoding = nil)
```

Writes all text (`value` parameter) to a file using a specified encoding (an integer code page is expected). If encoding is not specified `UTF-8` is used.

This method can raise `@InvalidType` exception (if `path` parameter is not string), `@InvalidValue` parameter (if code page is invalid) and `@IOFailed` parameter if something failed during an IO operation.

<a name="writeLines"></a>
## WriteLines

```swift
WriteLines(path, value, encoding = nil)
```

Takes an iteratable collection of lines as a `value` parameter (tuple, array, iterator, etc.) and writes all lines from this collection in order to a file located at the given `path` using a specified `encoding` (an integer code page is expected). If encoding is not specified `UTF-8` is used.

This method can raise `@InvalidType` exception (if `path` parameter is not string), `@InvalidValue` parameter (if code page is invalid) and `@IOFailed` parameter if something failed during an IO operation.

<a name="readBytes"></a>
## ReadBytes

```swift
ReadBytes(path)
```

Reads all bytes from a specified file into a [ByteArray](Library.Core.ByteArray.md).

This method can raise `@InvalidType` exception (if `path` parameter is not string) and `@IOFailed` parameter if something failed during an IO operation.

<a name="writeBytes"></a>
## WriteBytes

```swift
WriteBytes(path, value)
```

Write all bytes from a [ByteArray](Library.Core.ByteArray.md) (`value` parameter) to a specified file.

This method can raise `@InvalidType` exception (if `path` parameter is not string) and `@IOFailed` parameter if something failed during an IO operation.
[ByteArray](Library.Core.ByteArray.md)
