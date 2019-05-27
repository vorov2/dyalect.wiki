[Overview](#overview)

<a name="overview"></a>
## Overview
Dy supports structured exception handling which is adopted by multiple programming languages including such languages as C#. Dy even uses a similar construct:

```swift
try {
   foo(); //A method that might throw an exception
} catch x {
   //Exception handling logic
}
```

If an exception is thrown by the code inside `try` block a code inside `catch` block gets executed; otherwise code inside `catch` is simply ignored.