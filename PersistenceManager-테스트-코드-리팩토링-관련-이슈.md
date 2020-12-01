### 테스트 코드 리팩토링 관련 이슈
- createCountry, createTravel 관련 테스트에서 주입받은 dataLoader가 nil이 되어 네트워크 통신에서 timeout이 발생했다.

```swift
var dataLoader: DataLoader?

...

override func setUpWithError() throws {
    let session = URLSession(configuration: .default, delegate: nil, delegateQueue: nil)
    let dataLoader = DataLoader(session: session)
    persistenceManagerStub = PersistenceManagerStub(dataLoader: dataLoader)
    countryInfo = CountryInfo(name: countryName, lastUpdated: lastUpdated, flagImage: flagImage, exchangeRate: exchangeRate, currencyCode: currencyCode)
        travelInfo = TravelInfo(countryName: countryName, id: id, title: countryName, memo: memo, startDate: startDate, endDate: endDate, coverImage: coverImage, budget: budget, exchangeRate: exchangeRate)
}

// PersistenceManager 클래스 내부
private weak var dataLoader: DataLoader?

init(dataLoader: DataLoader) {
    self.dataLoader = dataLoader    
}
```

- 해당 이슈는 persistenceManager에서 dateLoader가 `weak` 참조를 하는데 테스트 setup 함수가 끝날 때 persistenceManager에 주입된 dataLoader의 메모리가 해제되면서 발생한 문제였다.
- setUp 함수 마지막에 `self.dataLoader = dataLoader` 를 통해 전역 변수에 저장해주어 해결할 수 있었다.
- [ARC](http://minsone.github.io/mac/ios/swift-automatic-reference-counting-summary) 학습이 매---우 필요하다 😦

<br>
