Welcome to the SwiftWhen wiki!

SwiftWhen is a lib for iOS to support switch like operator with possibility to be used in expression.

Example:
```swift
let result = When(number)
	.case({$0 < 0}) {"Number should be > 0"}
	.case(0) {"Invalid number"}
	.case(1)
	.case(2) {"Number is too low"}
	.case(3) {"Number is correct"}
	.case(4) {"Numbe is almost correct"}
	.default(nil) ?? "Number is too high"
```
Here we have a String by Int. 

[When](https://github.com/smakeev/SwiftWhen/wiki/When) for more details.