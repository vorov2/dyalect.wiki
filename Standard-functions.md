* [print](#print)
* [assert](#assert)

<a name="print"></a>
## print

```swift
print(args..., separator = ",", terminator = "\n")
```

`print` is a variadic function that accepts any number of arguments (of any type), converts them to strings, concatenates and prints to console (with a new line character at the end). It can be handy file testing or debugging:

```swift
func runJob(id, mode, data) {
    print(id, mode, data, separator: ";");
    //run some job
}
```
A `separator` is an optional argument that is printed between the provided values; it can be omitted and is `";"` by default. A `terminator` is an optional argument that is printed after the values, by default it is equal to a new line character `"\n"`.

<a name="assert"></a>
## assert

```swift
assert(expected, got)
```

`assert` function accepts two arguments, compares them and generates an exception if these arguments are not equal.
