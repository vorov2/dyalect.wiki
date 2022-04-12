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
File.ReadText(path, encoding = nil)
```

Reads all text from a file using a specified encoding (an integer code page is expected). If encoding is not specified `UTF-8` is used.

This method can raise `@InvalidType` exception (if `path` parameter is not string), `@InvalidValue` parameter (if code page is invalid) and `@IOFailed` parameter if something failed during an IO operation.

<a name="readLines"></a>
## ReadLines

```swift
File.ReadLines(path, encoding = nil)
```

Reads all text lines from a file using a specified encoding (an integer code page is expected). If encoding is not specified `UTF-8` is used. This method returns an array of lines.

This method can raise `@InvalidType` exception (if `path` parameter is not string), `@InvalidValue` parameter (if code page is invalid) and `@IOFailed` parameter if something failed during an IO operation.

<a name="writeText"></a>
## WriteText

```swift
File.WriteText(path, value, encoding = nil)
```

Writes all text (`value` parameter) to a file using a specified encoding (an integer code page is expected). If encoding is not specified `UTF-8` is used.

This method can raise `@InvalidType` exception (if `path` parameter is not string), `@InvalidValue` parameter (if code page is invalid) and `@IOFailed` parameter if something failed during an IO operation.

<a name="writeLines"></a>
## WriteLines

```swift
File.WriteLines(path, value, encoding = nil)
```

Takes an iteratable collection of lines as a `value` parameter (tuple, array, iterator, etc.) and writes all lines from this collection in order to a file located at the given `path` using a specified `encoding` (an integer code page is expected). If encoding is not specified `UTF-8` is used.

This method can raise `@InvalidType` exception (if `path` parameter is not string), `@InvalidValue` parameter (if code page is invalid) and `@IOFailed` parameter if something failed during an IO operation.

<a name="readBytes"></a>
## ReadBytes

```swift
File.ReadBytes(path)
```

Reads all bytes from a specified file into a [ByteArray](Library.Core.ByteArray.md).

This method can raise `@InvalidType` exception (if `path` parameter is not string) and `@IOFailed` parameter if something failed during an IO operation.

<a name="writeBytes"></a>
## WriteBytes

```swift
File.WriteBytes(path, value)
```

Write all bytes from a [ByteArray](Library.Core.ByteArray.md) (`value` parameter) to a specified file.

This method can raise `@InvalidType` exception (if `path` parameter is not string) and `@IOFailed` parameter if something failed during an IO operation.
[ByteArray](Library.Core.ByteArray.md)

<a name="pathExists"></a>
## Exists

```swift
File.Exists(path)
```

Returns `true` if a given path references an existing file. This method can raise `@InvalidValue` exception
if `path` operand contains illegal characters for the path.

<a name="create"></a>
## Create

```swift
File.Create(path)
```

Creates a new file. Can raise `@InvalidType`, `@InvalidValue` or `@IOFailed` exception.

<a name="delete"></a>
## Delete

```swift
File.Delete(path)
```

Deletes an existing file. Can raise `@InvalidType`, `@InvalidValue` or `@IOFailed` exception.

<a name="copy"></a>
## Copy

```swift
File.Copy(source, destination)
```

Copies a `source` file to a `destination` folder. Can raise `@InvalidType`, `@InvalidValue` or `@IOFailed` exception.

<a name="move"></a>
## Move

```swift
File.Move(source, destination)
```

Move a `source` file to a `destination` folder. Can raise `@InvalidType`, `@InvalidValue` or `@IOFailed` exception.

<a name="getAttributes"></a>
## GetAttributes

```swift
File.GetAttributes(path)
```

Returns file attributes of the file at the specified `path`. This method returns a tuple with the following boolean fields: `readOnly`, `hidden`, `system`, `directory`, `archive`, `device`, `normal`, `temporary`, `sparseFile`, `reparsePoint`, `compressed`, `offline`, `notContentIndexed`, `encrypted`, `integrityStream`, `noScrubData`. Method can raise `@InvalidType`, `@InvalidValue` or `@IOFailed` exception.

<a name="setAttributes"></a>
## SetAttributes

```swift
File.SetAttributes(path, values...)
```

Set file attributes to file at the specified `path`. Accepts a variable number of attribures, presented as strings. The following strings are accepted: `readOnly`, `hidden`, `system`, `directory`, `archive`, `device`, `normal`, `temporary`, `sparseFile`, `reparsePoint`, `compressed`, `offline`, `notContentIndexed`, `encrypted`, `integrityStream`, `noScrubData`. Method can raise `@InvalidType`, `@InvalidValue` or `@IOFailed` exception.

```swift
"/home/file.txt" |> File.SetAttributes("readOnly", "hidden")
```

<a name="getCreationTime"></a>
## GetCreationTime

```swift
File.GetCreationTime(path)
```

Gets `DateTime` in UTC format when a file was created.

<a name="getLastWriteTime"></a>
## GetLastWriteTime

```swift
File.GetLastWriteTime(path)
```

Gets `DateTime` in UTC format when a file was last written to.

<a name="getLastAccessTime"></a>
## GetLastAccessTime

```swift
File.GetLastAccessTime(path)
```

Gets `DateTime` in UTC format when a file was last accessed.

<a name="SetCreationTime"></a>
## SetCreationTime

```swift
File.SetCreationTime(path, value)
```

Sets `DateTime` (`value` parameter) in UTC format when file was created.

<a name="SetLastWriteTime"></a>
## SetLastWriteTime

```swift
File.SetLastWriteTime(path, value)
```

Sets `DateTime` (`value` parameter) in UTC format when file was last written to.

<a name="SetLastAccessTime"></a>
## SetLastAccessTime

```swift
File.SetLastAccessTime(path, value)
```

Sets `DateTime` (`value` parameter) in UTC format when file was last accessed.