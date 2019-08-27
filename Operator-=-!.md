## =>!

=>! checks if left part is nil. If it is not nil it returns it as the result.
If left part is nil the operator will return the result of it's right part block.
This block will return non optional result.

```swift
precedencegroup OptionalLogicalFollowng {
	lowerThan: LogicalDisjunctionPrecedence
	higherThan: DefaultPrecedence
	associativity: left
	assignment: false
}

infix operator =>!: OptionalLogicalFollowng
func =>! <Type>(lhs: Type?, rhs: ()->Type) -> Type 
```