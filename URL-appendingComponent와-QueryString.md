### 문제

이런 식으로 appendingComponent 메서드를 통해 ?를 넣어주게 되면 

```swift
absoluteURL = absoluteURL.appendingPathComponent("?" + queryPathString)
```

예상

https://example.com/user?id=1

실제 

https://example.com/user%3Fid=1

그냥 퍼센트 인코딩이라 별 상관없는거 아냐?라고 생각할 수 있지만, 

?를 경로로 인식하면서 요청에 실패하게 된다. 

### 해결방법

직접 만들면 된다!