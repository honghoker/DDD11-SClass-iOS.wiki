 ## 최대 줄길이
- 100자 이내

## 들여쓰기
<img width="821" alt="image" src="https://github.com/honghoker/DDD11-SClass-iOS/assets/50417461/5d409099-fa2a-419f-b9e9-3d80cded9361">

- 2 space

## 네이밍
약어를 지양하고 명확한 이름을 사용합니다.
- UpperCamelCase
  - class
  - struct
  - enum
  - extension
  - protocol

- lowerCamelCase
  - property
  - function
  - parameter

## MARK
- Mark 기준 위 아래는 빈줄
```swift

// MARK: - Message

func test() {

}


```

## import
- 알파벳 순으로 정렬
```swift

// UI 프레임워크
import SwiftUI

// 모듈
import Core
import DesignSystem

// 서드파티
import ComposableArchitecture
import Kingfisher

```

