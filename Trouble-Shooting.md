## 2020.11.23 월요일
#### `해결 중` An NSManagedObject of class '클래스 이름' must have a valid NSEntityDescription. (NSInvalidArgumentException)
- test 코드 작성 중, 새로운 국가 객체를 create 후 저장하는 과정에서 생긴 문제
- entity의 country name과 extension 파일의 name이 달라서일까?

<br>

## 2020.11.24 화요일
#### `해결 완료` 국가 선택 화면을 dismiss 후 다시 열었을 때, 국가 목록이 중복으로 나타나는 문제
- CountryListViewController 에 있는 CountryListViewModel이 메모리가 해제되지 않고 기존의 데이터에서 `갱신`되어 나타나는 문제
    - CountryListViewController이 appear 되면 CountryListViewModel의 `needFetchItems` 메소드를 통해 뷰모델 내부의 countries 데이터에 `코어 데이터`에서 `fetch`된 나라 목록이 들어가게 된다.
    - 이 때, 기존의 뷰모델 (이미 나라 목록이 저장된 상태)에 다시 한번 나라 목록이 저장되어 같은 나라 정보들이 dataSource를 통해 `중복`되어 나타난다.
    - TravelListViewController에서 뷰모델을 주입하지 않고, `TravelListViewModel`이 create하여 주입하는 방식을 통해 해결
