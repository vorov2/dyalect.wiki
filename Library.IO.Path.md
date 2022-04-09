* [Overview](#overview)
* [Static methods](#static)

<a name="overview"></a>
# Overview

`Path` data type contains methods that can be used for path resultion and other file system related operations.


<a name="static"></a>
# Static methods

<a name="getCurrentDirectory"></a>
## GetCurrentDirectory

```swift
Path.GetCurrentDirectory()
```

Returns a current directory.

<a name="getFullPath"></a>
## GetFullPath
```swift
Path.GetFullPath(path)
```

Transforms a relative path into an absolute path.

<a name="getDirectory"></a>
## GetDirectory

```swift
Path.GetDirectory(path)
```

Get a directory for a current file.

<a name="getExtension"></a>
## GetExtension

```swift
Path.GetExtension(path)
```

Returns an extension for a file name.

<a name="getFileName"></a>
## GetFileName

```swift
Path.GetFileName(path)
```

Returns a file name without a path component.

<a name="getPathRoot"></a>
## GetPathRoot

```swift
Path.GetPathRoot(path)
```

Get a path root.

<a name="getFileNameWithoutExtension"></a>
## GetFileNameWithoutExtension

```swift
Path.GetFileNameWithoutExtension(path)
```

Returns a file name without extension.

<a name="combine"></a>
## Combine

```swift
Path.Combine(path, other)
```

Combines two paths into a single path. This method can raise `@InvalidValue` exception
if one of the operands contains illegal characters for the path.

<a name="pathExists"></a>
## Exists

```swift
Path.Exists(path)
```

Returns `true` if a given path references an existing directory or file. This method can raise `@InvalidValue` exception
if `path` operand contains illegal characters for the path.

<a name="enumerateFiles"></a>
## EnumerateFiles

```swift
Path.EnumerateFiles(path, mask = nil)
```

Enumerates files in a given directory, can raise `@InvalidType`, `@InvalidValue` or `@IOFailed` exceptions.
An optional `mask` parameter can be used to specify a mask, e.g. `""*.txt"`. Returns an iterator.

<a name="enumerateDirectories"></a>
## EnumerateDirectories

```swift
Path.EnumerateDirectories(path, mask = nil)
```

Enumerates directories in a given directory, can raise `@InvalidType`, `@InvalidValue` or `@IOFailed` exceptions.
An optional `mask` parameter can be used to specify a mask, e.g. `""*.txt"`. Returns an iterator.