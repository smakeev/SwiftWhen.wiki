## Welcome to the SwiftWhen wiki!

SwiftWhen is a lib for iOS to support expression like functional casting between types.

To use add lib to your project and add
```swift
import SwiftWhen
```
or just add ```SwiftWhen.swift``` directly to your project.

It provides several ways.
### A switch like operator ```When```
```When``` is a class providing interface similar to ```switch``` operator but with possibility to be used in expression.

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

### ```when``` function. 

If you have a rule how to create one type from another you may create a new function to be used in an expression or use ```when``` function which simply wraps this operation inside it's handler
```swift
let result = when(source) {
	//Here could be any culculations 
        let resultOfCulculations = calculations()
	return resultOfCulculations
}
``` 

[when](https://github.com/smakeev/SwiftWhen/wiki/when-function) for more details.

### Operators chaining casting.
```swift
let result = state == .finished => { 0 } =>? {
	state == .working || state == .pausing => { 1 } =>? {
		 state == .idle || state == .preparing || state == .ready => { 2 } =>! {
			3
		 }
	}
}
```

[Operators](https://github.com/smakeev/SwiftWhen/wiki/Operators) for more details.