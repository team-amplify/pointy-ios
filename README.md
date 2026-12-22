# Pointy iOS SDK

포인티(Pointy) 오퍼월을 iOS 앱 안에서 여는 SDK 의 배포용 Swift Package 다. 이 저장소에는 `Package.swift` 와 릴리스의 `Pointy.xcframework.zip` 만 있다.

## 넣기

Xcode 의 **File › Add Package Dependencies…** 에 이 저장소 주소를 넣는다.

```
https://github.com/team-amplify/pointy-ios
```

`Package.swift` 로 받으면:

```swift
.package(url: "https://github.com/team-amplify/pointy-ios", from: "0.2.0")
```

- 패키지가 선언하는 최소 OS 는 iOS 15.0 이다. 오퍼월 화면이 열리는 하한은 iOS 16.4 이고, 그 아래 기기에서는 열기가 `unsupportedEnvironment` 로 끝난다.
- 정적 프레임워크라 링크만 하면 된다.
- 판은 semver 다. 1.0 전(0.x)에는 판 사이에 호환되지 않는 변경이 있을 수 있다.

연동 순서(앱 키·사용자 알리기·열기)는 연동 등록 때 받는 지면 임베드 가이드를 따른다.

## 사용 조건

오픈소스가 아니다. 포인티와 매체 연동 계약을 맺은 회사만 계약한 앱에 넣어 쓸 수 있다 — 회사 전용 약관 [`LICENSE.md`](LICENSE.md)(Pointy SDK License, Proprietary)를 따른다.
