## 데이터 모델 정하기
- Travel, Country, Record 에 대한 `데이터 구조` 구현
- `Core Data` 학습 및 적용 (진행중)
- 나라 정보 json 데이터 생성
   - 각 나라 코드로 currencyCode, countryName 받아오기 (NS어쩌구,,?)
- `https://flagpedia.net` <- 여기에서 나라 국기 이미지 받아오기
   - ex) 우리나라 국기를 120 크기로 가져오기 : https://flagcdn.com/h120/kr.jpg

```swift
let urlString: String = "https://flagcdn.com/h120/kr.jpg"
guard let url = URL(string: urlString) else { return }
let data = try? Data(contentsOf: url)
let image = UIImage(data: data ?? Data())
```

## 환율 API
[European Central Bank](https://exchangeratesapi.io/)  
[한국수출입은행 환율정보 API](https://www.koreaexim.go.kr/site/program/openapi/openApiView?menuid=001003002002001&apino=2&viewtype=C)