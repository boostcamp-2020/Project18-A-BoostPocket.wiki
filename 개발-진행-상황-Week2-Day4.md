## TravelListViewModel 기능 구현
- TravelListViewModel 테스트 및 메소드 구현
    - numberOfItem, cellForItemAt, needFetchItems, deleteTravel
- persistenceManager의 travel fetch 시 `startDate`를 기준으로 정렬하도록 구현

<br>

## 여행 목록 화면 구현
- 랜덤하게 사용될 커버 사진 `Assets` 에 추가
    - 추후에 추가 예정 (중복 방지)
### TravelListCollectionView
- 여행 목록에 사용될 CollectionView cell xib 로 생성
    - 레이아웃에 따라 cell을 두가지로 나누어 구현
    - 좌측 상단 네가지 아이콘 -> `default`, `square`, `rectangle`, `hamburger`
    - cell의 **spacing**과 **inset**을 코드로 정의해줌

```swift
let flowLayout = UICollectionViewFlowLayout()
flowLayout.minimumInteritemSpacing = 0
travelListCollectionView.setCollectionViewLayout(flowLayout, animated: true)
```
```swift
func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, insetForSectionAt section: Int) -> UIEdgeInsets {
    return UIEdgeInsets(top: 0, left: 15, bottom: 0, right: 15)
}
```

<br>

<img src="https://user-images.githubusercontent.com/65107199/100370285-63cc2080-3049-11eb-81fb-2c3bc2b9d492.png" width=300;>


<br>


- 헤더를 현재 진행 중인 여행, 지나간 여행, 다가올 여행으로 나누어 `섹션` 구분 후 적절한 섹션에 travel 배치
- `supplementaryViewProvider`를 통해 header configure

<br>

```swift
// applySnapshot 메소드 내에서
snapshot.appendSections([TravelSection])
snapShot.appendItems([travel], toSection: section)

...

func configureDataSource() -> DataSource {

...

dataSource.supplementaryViewProvider = { (collectionView, kind, indexPath) in
    guard let sectionHeader = collectionView.dequeueReusableSupplementaryView(ofKind: kind, withReuseIdentifier: TravelHeaderCell.identifier, for: indexPath) as? TravelHeaderCell else { return UICollectionReusableView() }
            
    let section = dataSource.snapshot().sectionIdentifiers[indexPath.section]
    sectionHeader.configure(with: section, numberOfTravel: self.travelListViewModel?.travels.count ?? 0)
    return sectionHeader
    }

...

}
```

<br>

- diffable Data Source 활용
    - 추가, 삭제 시 자연스러운 애니메이션 적용

<br>

![week2-day4](https://user-images.githubusercontent.com/65107199/100371275-e1dcf700-304a-11eb-965f-62d8322e3257.gif)

<br>
