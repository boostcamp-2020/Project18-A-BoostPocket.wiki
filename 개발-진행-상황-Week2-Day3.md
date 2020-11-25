## CI 도구 적용
- `github Actions` 를 활용하여 테스트 자동화
- dev, master 브랜치로 `Pull Request` 실행 시 테스트 진행하도록 설정

<br>

## 국가 선택 화면에 SectionIndexTitle 적용
- `SectionTitledDiffableDataSource` 활용하여 각각의 section에 firstConsonant 를 기준으로 정렬
- 정렬 및 섹션화된 indexPath를 잘못 가져오는 이슈가 생김 -> `dataSource.itemIdentifier(for: selectedIndexPath)` 를 통해 indexPath로 해당 item 정보를 가져오는 방법으로 해결

<br>

## CountryViewModel, CountryProvider 관련 리팩토링
- 테스트코드 변수명 변경 `flag -> flagImage`
- 테스트코드 폴더로 구분하여 정리
- CountryProvider의 countries 옵셔널 제거
- PersistenceManager에서 `fetch` 실패하더라도 빈 배열 반환하도록 수정
- CountryProviderStub은 불필요하여 제거

<br>

## TravelProvider 테스트 및 기능 구현
- createTravel, fetch에 대한 테스트 작성 후 기능 구현

<br>

## PersistenceManager Create 메소드 개선
- 기존에는 object를 core data에 새로 생성할 때, 각각의 entity마다 분리된 메소드를 써서 적용할 수 있었음
- createObject 메소드로 `모든 entity`에 대하여 대응할 수 있도록 개선함
- 파라미터로 `entityType`(ex. countryType, travelType ...)을 받아 메소드 내부에서 `분기처리` (추후에 `generic` 활용 고려)
- createObject 메소드의 반환 타입은 `DataModelProtocol` 타입으로 지정