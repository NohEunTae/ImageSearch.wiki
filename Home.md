# What's New in Swift (5.0 / 5.1)

## Swift 5.0

### [Set / Dictionary]

1. 새로 생성된 Set / Dictionary 인스턴스마다 다른 hash seed를 사용

1. 결과적으로 동등한 Set / Dictionary의 요소 순서는 이전 버전보다 훨씬 더 자주 다르게 됨

### [Hash]

1. Cocoa Object의 일관성 없는 해싱을 방지하기 위해, NSObject의 hashValue 프로퍼티는 더이상 override 할 수 없음

2. hashValue의 override는 Swift 4.2에서 deprecated 되었음

3. hashing과 equlity는 함께 움직여야 함 (hash를 override했으면 isEqual도 override, 반대도 마찬가지)

![](/Users/st/Documents/hash_isEqual.png)