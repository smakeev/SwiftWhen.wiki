Operators:
SwiftWhen provides several operators. 
```swift
var nonOptionalResult = 3
nonOptionalResult =? state == .finished => { 0 } =>? {
	state == .working || state == .pausing => { 1 } =>? {
		state == .idle || state == .preparing || state == .ready => { 2 }
	}
}
```

```swift
true => true => true == true
let result = left =>? { middle } =>? { right } =>! { default }
let result = leftCondition == true => { ifBranch } =>? { middleCondition => { elseIfBranch}  =>! { default }}
```

### [=>](https://github.com/smakeev/SwiftWhen/wiki/Operator-=＞)
### [=>?](https://github.com/smakeev/SwiftWhen/wiki/Oprator-=＞%3F) 
### [=>!](https://github.com/smakeev/SwiftWhen/wiki/Operator-=＞!)
### [=?](https://github.com/smakeev/SwiftWhen/wiki/Operator-=%3F)