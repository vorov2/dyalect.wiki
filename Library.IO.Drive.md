* [Overview](#overview)
* [Properties](#properties)
* [Methods](#methods)
* [Static methods](#static)

<a name="overview"></a>
# Overview

The type `Drive` provides access to information on a drive.

<a name="properties"></a>
# Properties

<a name="availableFreeSpace"></a>
## AvailableFreeSpace
```swift
AvailableFreeSpace
```

 Indicates the amount of available free space on a drive, in bytes.

<a name="format"></a>
## Format
```swift
Format
```
Gets the name of the file system. This property can throw `@IOFailed` exception.

<a name="isReady"></a>
## IsReady
```swift
IsReady
```
Returns `true` if a drive is ready.

<a name="type"></a>
## Type
```swift
Type
```
Gets the drive type, such as CD-ROM, removable, network, or fixed.

<a name="root"></a>
## Root
```swift
Root
```
Gets the root directory of a drive.

<a name="totalFreeSpace"></a>
## TotalFreeSpace
```swift
TotalFreeSpace
```
Gets the total amount of free space available on a drive, in bytes. This property can throw `@IOFailed` exception.

<a name="totalSize"></a>
## TotalSize
```swift
TotalSize
```
Gets the total size of storage space on a drive, in bytes. This property can throw `@IOFailed` exception.

<a name="label"></a>
## Label
```swift
Label
```
Gets the label of a drive. This property can throw `@IOFailed` exception.

<a name="methods"></a>
# Methods

<a name="clone"></a>
## Clone

```swift
Clone()
```

Works as an identity function. See article about [`Object`](Object#clone) for more details.

<a name="has"></a>
## Has

```swift
Has(member)
```

`Has` checks if a given object has a specified instance member - a method, property or an operator. See article about [`Object`](Object#has) for more details.

<a name="getType"></a>
## GetType
```swift
GetType()
```
Returns an instance of `TypeInfo` with type information.

<a name="toString"></a>
## ToString
```swift
ToString()
```
Returns a string representation of this instance.

<a name="statics"></a>
# Static methods

<a name="getDrives"></a>
## GetDrives
```swift
Drive.GetDrives()
```
Returns an array with all available drives presented as instances of `Drive` type. This method can throw `@IOFailed` exception.
