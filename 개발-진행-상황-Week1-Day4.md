## 데이터 모델 구조 수정
- 나라 정보를 `코어 데이터`에 저장
   - 환율을 네트워크 통신으로 가져오지 못하는 경우를 대비
- `환율 api` 요청 테스트
   - [European Central Bank](https://exchangeratesapi.io/)   
   - [한국수출입은행 환율정보 API](https://www.koreaexim.go.kr/site/program/openapi/openApiView?menuid=001003002002001&apino=2&viewtype=C)
- 국기 이미지 URL을 통해 [여기서](https://flagpedia.net/) 받아오는 기능 테스트

## 화면 구현 사항
- 여행 목록 화면, 나라 선택 화면, 여행 상세 페이지 생성
- 나라 선택 화면 더미 데이터를 통해 tableView selection 기능 테스트
- 화면 전환 기능 구현