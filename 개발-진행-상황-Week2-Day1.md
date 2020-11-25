## SwiftLint 추가
- 코드의 통일성을 위해 `SwiftLint` 추가

<br>

## Flagkit Cocoapods 추가
- 국기 이미지 import를 위해 `Flagkit` 활용
```swift
let countryCode = Locale.current.regionCode!
let flag = Flag(countryCode: countryCode)!

// Retrieve the unstyled image for customized use
let originalImage = flag.originalImage

// Or retrieve a styled flag
let styledImage = flag.image(style: .circle)
```
- 기존의 방법인 url로부터 이미지 로드하는 방법은 앱 초기 실행시 드는 시간 문제로 활용 x

<br>

## 네트워크 모델 테스트코드 작성
- NetworkManager 프레임워크 생성
    - `DataLoadable` 프로토콜을 채택한 `DataLoader` 클래스를 생성하고, `Unit Test` 코드 작성. 이 후에 TDD 단계에 따라 테스트 코드 및 클래스 메소드 구현
    - Unit Test의 경우 `DataLoaderStub`이라는 DataLoader mock 클래스와 객체를 생성하여 테스트 진행.

<br>

## CoreData 엔티티 생성
- `Travel`, `Country` 엔티티 및 각각의 속성 추가

<br>

## PersistenceManager 객체 생성
- AppDelegate 에서 관리하던 persistenceContainer를 Manager 클래스로 `추상화`

<br>

## CountryProvider 구현
- `ViewModel`과 `PersistenceContainer` 사이에서 의존성을 관리할 `CountryProvider` 구현
- create, fetch에 관한 테스트 코드 구현

<br>

## 국가 정보 저장 구현
- 앱 최초 실행 시 국가 정보 받아서 `CoreData`에 저장하는 기능 구현
- `SceneDelegate`에서 CountryProvider를 통해 setUp
- CoreData에 이미 저장된 국가 정보가 있으면 `분기 처리`를 통해 해당 과정 생략