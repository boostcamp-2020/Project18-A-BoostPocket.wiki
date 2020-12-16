### LaunchScreen 구현
> 완성된 화면

<img src="https://user-images.githubusercontent.com/65107199/102327644-5f9c7e80-3fc9-11eb-8618-fe637ff8d933.gif" width=300>

- 앱이 초기에 실행될 때 국가 정보가 API 통신을 통해 **Core Data**에 저장된다.
- 그 과정에 사용자에게 보여줄 <u>로딩 화면</u>을 구현하기로 하였다.
- 기본적으로 제공되는 LaunchScreen 에서는 custom ViewController가 적용이 되지 않아 `정적인` 화면밖에 표현할 수 없다.
- 애니메이션을 활용하여 동적인 모션을 보여주기 위해 약간의 ~~꼼수(?)~~ 를 썼다.

<br>

### 과정
#### View에 draw 하기
- LaunchScreen 에 초기 화면을 애니메이션 첫 화면과 일치하도록 배경색을 설정해준다.

![](https://i.imgur.com/TikLWPw.png)

- UIView를 상속 받은 새로운 뷰를 만든다.
- draw 함수 내에 원하는 path와 animation, layer를 생성한다.
    - Pie Chart 때와 마찬가지로 UIBezierPath로 path를 그린다. `BoostPocket의 B 모양으로`
    - CALayer를 생성해 contents에 비행기 이미지를 등록한다.
    - CAShapeLayer를 생성해 path를 등록해준다. 점선을 표현하기 위해 `DashPattern`을 적용해준다.
```swift
pathLayer.lineDashPattern = [NSNumber(value: 10)]
```
- 각각의 layer에 대한 CABasicAnimation을 생성 및 추가 해준다.
    - 비행기 keypath: `position`
    - 루트 keypath: `strokeEnd`
- 비행기 애니메이션의 경우 path를 따라 rotation이 되어야 하기 때문에 `rotateMode`를 자동으로 설정한다.
```swift
positionAnimation.rotationMode = .rotateAuto
```
<br>

#### 뷰로 LaunchScreen 인 척 하기
- 이제 앱 초기 화면인 여행 목록 화면에 LoadingView를 추가해야 한다.
- TravelListViewController의 viewDidLoad에서 새로운 LoadingView를 추가한다.
```swift
private func presentLoadingView() {
    let curveView = LoadingView(frame: CGRect(x: 0, y: 0, width: view.frame.width, height: view.frame.height))
    curveView.center = self.view.center
    self.navigationController?.view.addSubview(curveView)
}
```
> NavigationBar까지 완벽하게 가려주기 위해 navigationController의 view에 서브뷰로 넣어주었다.

- `CAAnimationDelegate`를 채택하여 애니메이션이 종료됐을 경우, view를 삭제해준다.

```swift
extension LoadingView: CAAnimationDelegate {
    func animationDidStop(_ anim: CAAnimation, finished flag: Bool) {
        UIView.animate(withDuration: 0.5, animations: {
            self.alpha = 0
        }, completion: { _ in
            self.removeFromSuperview()
        })
    }
}
```
> fade out 효과를 주기 위해 animate 안에 넣어주었다!

<br>