## =>

There are two => operators.
```swift
precedencegroup LogicalFollowng {
	lowerThan: LogicalDisjunctionPrecedence
	higherThan: OptionalLogicalFollowng
	associativity: left
	assignment: false
}
infix operator => : LogicalFollowng
```
One is Bool => Bool. This is an implication function.
```
true => true - true.
true => false - false
false => true - false
false => false - true
```
```swift
func => (lhs: Bool, rhs: Bool) -> Bool
```

The second checks if the left part is true, if so it returns the result of right block execution.
In other case it returns nil.
```swift
func => <Type>(lhs: Bool, rhs: () -> Type) -> Type? 
```
```swift
let result = condition => { value }
```
This is equal to:
```swift
let result = condition ? value : nil
```