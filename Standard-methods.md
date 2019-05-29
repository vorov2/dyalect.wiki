There are several methods that are universally supported by all data types in Dyalect. This article contains a short discussion one these methods:

* [toString](#toString)
* [clone](#clone)

<a name="toString"></a>
## toString

```swift
toString()
```

This method doesn't accept any arguments and returns a string representation of an object. Normally a string representation is the same as an object literal, e.g. a string representation of an array `[1, 2, 3]` would be `"[1, 2, 3]"`.

<a name="clone"></a>
## clone

```swift
clone()
```

`clone` is a method without arguments which returns a copy of an object. A default behavior (which may be overriden in particular types) is to return a shallow copy.