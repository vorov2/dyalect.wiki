![](https://img.shields.io/badge/completed-20%25-red.svg)

* [print](#print)

<a name="print"></a>
## print(args...)

`print` is a variadic function that accepts any number of arguments (of any types), converts them to strings, concatenates and prints to console (with a new line character at the end). It can be handy file testing or debugging:

```swift
func runJob(id, mode, data) {
    print(id, mode, data);
    //run some job
}
```
