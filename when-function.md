## A global when function
```swift
func when<Type, ResultType> (_ source: Type, handler: (Type) -> ResultType) -> ResultType
```
```source``` is a value of ```Type``` to be transformed to ```ResultType```.
```handler``` is a block - how to cast. 

```swift
let c = when(number) {
	//Here could be any culculations 
	return $0 >= 10 ? "Big number" : "Small number"
}
``` 
