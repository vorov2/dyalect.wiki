* [Overview](#overview)
* [Properties](#properties)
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

<a name="statics"></a>
# Static methods

<a name="getDrives"></a>
## GetDrives
```swift
Drive.GetDrives()
```
Returns an array with all available drives presented as instances of `Drive` type. This method can throw `@IOFailed` exception.
