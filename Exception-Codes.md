Fill this wiki only an exception will show to mobile interface.

```swift
enum ExceptionCode: Int {
  
  /*
   All exception codes in this enumaration must be handled in base class
  */
  
  case EmailOrPasswordWrong = 1
  case ThereIsNoUserWithEmail
  case ThereIsaMemberWithEmail
}
```