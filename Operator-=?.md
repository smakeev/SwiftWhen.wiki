## =? 
=? is an assign operator. It will assign only if the right part is not nil.
If the right part is nil the left part will stay with no changes.

```swift
infix operator =? : AssignmentPrecedence
func =? <Type>(lhs: inout Type, rhs: Type?) -> Void
```

### example:

```swift
var intVar = 0
intVar =? optinalInt 
```

This is equal to:
```swift
var intVar = optinalInt ?? 0
```

