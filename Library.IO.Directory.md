* [Overview](#overview)
* [Static methods](#static)

<a name="overview"></a>
# Overview

`Directory` data type contains methods that can be used for directory related tasks, including creation, deletion, moving and copying.


<a name="static"></a>
# Static methods

<a name="exists"></a>
## Exists

```swift
Directory.Exists(path)
```

Returns `true` if a given path references an existing directory. This method can raise `@InvalidValue` exception
if `path` operand contains illegal characters for the path.

<a name="create"></a>
## Create

```swift
Directory.Create(path)
```

Creates a directory at a given path. This method can raise `@InvalidValue` or `@IOFailed` exceptions.

<a name="delete"></a>
## Delete

```swift
Directory.Delete(path)
```

Deletes a directory at a given path. This method can raise `@InvalidValue` or `@IOFailed` exceptions.

<a name="copy"></a>
## Copy

```swift
Directory.Copy(path, other)
```

Copies a directory from one path to another. This method can raise `@InvalidValue` or `@IOFailed` exceptions.

<a name="move"></a>
## Move

```swift
Directory.Move(path, other)
```

Moves a directory from one path to another. This method can raise `@InvalidValue` or `@IOFailed` exceptions.