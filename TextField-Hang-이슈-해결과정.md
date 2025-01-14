# 🛠 발견된 문제
TextField를 선택했을 경우 250~600ms의 행이 발견되었습니다.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/e4cb895f-8cfe-430e-b8bc-8a9225bbb443" />

원인으로 기존 UI들의 Constraint 오류로 인해 키보드 레이아웃을 설정하는 중행이 발생했다는 가설을 세웠습니다.
Constraint를 정확히 설정 후 유의미한 관련이 있는지 확인해보는 작업을 하였습니다.

# 진행상황
## TextField를 클릭했을 때 경고 메시지 (Simulator)
```
UIKeyboardLayoutStar implements focusItemsInRect: - caching for linear focus movement is limited as long as this view is on screen.

AddInstanceForFactory: No factory registered for id <CFUUID 0x6000003359e0> F8BB1C28-BAE8-11D6-9C31-00039315CD46
       LoudnessManager.mm:709   unable to open stream for LoudnessManager plist

126979          HALC_ProxyIOContext.cpp:1619  HALC_ProxyIOContext::IOWorkLoop: skipping cycle due to overload

NSBundle file:///Library/Developer/CoreSimulator/Volumes/iOS_22A3351/Library/Developer/CoreSimulator/Profiles/Runtimes/iOS%2018.0.simruntime/Contents/Resources/RuntimeRoot/System/Library/PrivateFrameworks/MetalTools.framework/ principal class is nil because all fallbacks have failed
```
> iOS에서 키보드 레이아웃과 포커스를 처리하는 내부 구현과 관련된 메시지입니다. “포커스 이동 최적화가 제한적일 수 있다” 정도를 알려주는 시스템 레벨 경고

## TextField를 클릭했을 때 경고 메시지 (실기기)
```
Can't find or decode reasons
Failed to get or decode unavailable reasons
Can't find or decode disabled use cases
Can't find or decode reasons
Failed to get or decode unavailable reasons
<0x10194d040> Gesture: System gesture gate timed out.
```
> iOS 내부에서 특정 “reason(사유)”나 “use case”를 조회하려 했는데, 해당 데이터를 찾지 못하거나 decode에 실패했다는 메시지입니다.
예를 들어, 시스템이 왜 특정 기능(카메라, 마이크 등)을 ‘사용 불가’ 또는 ‘사용 제한’ 처리했는지 내부적으로 파악하기 위해 reason을 가져오지만, 그 값이 없거나 정상적으로 해석되지 못할 때 남기는 로그입니다. Gesture: System gesture gate timed out는 iOS 제스처 처리 중 일정 시간 안에 처리가 완료되지 않아 “gate timed out”이 발생했다는 의미입니다.
실기기에서 사용자가 특정 제스처를 했을 때 시스템이 더 이상 기다리지 않고 처리를 중단하거나, 내부적으로 Time-out이 발생했을 때 찍힙니다.
앱에 직접적인 오류라기보다는 iOS UI 제스처 처리에서 발생하는 경고성 로그로 보시면 됩니다.

### Constraint 에러 찾기
1. ProgressBar

<img width="300" alt="image" src="https://github.com/user-attachments/assets/cea7d728-2184-406f-994a-e42805d36345" />

* ProgressBar 컴포넌트에서 layoutSubViews메서드에 Constraint를 재설정하는 코드가 있어,
 애니메이션으로 인한 Constraint변경과, 부모에서 Layout을 지정 하는 등 여러번 호출되어 Constraint가 중복으로 설정되던 문제가 발생했었습니다.
```swift
// 기존코드
override func layoutSubviews() {
    super.layoutSubviews()
    setupProgressBar()
}
```
Layout의 설정을 Init 시점에서 설정하도록 하였고,
progressBarWidthConstraint가 최초 한번만 설정되도록하기 위해
초기 Width가 지정되거나 Animation이 진행중일 때는 early return하였습니다.
```swift
// 개선코드
init() {
        super.init(frame: .zero)
        setupProgressBar()
}

override func layoutSubviews() {
    super.layoutSubviews()
        
    guard !didSetInitialWidth, !isAnimating else { return }
        
    progressBarWidthConstraint?.constant = bounds.width
    didSetInitialWidth = true
}
```

2. AlertController

<img width="300" alt="image" src="https://github.com/user-attachments/assets/f6ff48ea-eef3-41a8-9b44-24420f90f522" />

* StackView 내부에서 Bottom, top Constraint를 잡는 뷰 가 있어서 오류가 발생했었음.

3. ASMusicPlayerView

<img width="300" alt="image" src="https://github.com/user-attachments/assets/3af2cd77-c5ac-408e-8ad6-580312af5bda" />

* Constraint가 잘못되었다고 오류가 뜨나 복잡해서 아직 미해결


### 결과
* TextField가 있는 부분에서 Constraint 문제를 해결한 후, 실기기(13 mini)에서 hang을 발견하지는 못했습니다.
* Micro Hang까지는 안잡히는 것 같습니다.
* 정확하게 가설이 맞다고는 느껴지지는 않았던 것이 빈 깡통 프로젝트에서 TextField를 클릭했을 때도 300ms의 행이 발생했었습니다 내부적으로 Gesture의 이벤트를 처리하는 속도가 느린게 아닌가 라는 가설이 추가적으로 생겼습니다만 당장에 해결할 수 없는 문제라 생각이 들었습니다.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/8489e743-f00e-4493-b229-57e8dd0bcd3c"/>

## TMI

## TextField를 클릭했을 때 발생한 행 (약 300ms)
빈 깡통 프로젝트에서 TextField를 클릭했을 때도 300ms의 행이 발생하긴 합니다.
Xcode에서 Run했을 때만 뭔가.. 발생하는 느낌이 들었습니다(찝찝하네용) 실제 앱을 빌드만 시켜놓고, 따로 앱을 실행했을 때는 행이 크게 받는 느낌은 들지 않었습니다.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/d2aa50ad-3ac2-4987-88b3-2ce193047143" />

### 관련 링크
[개발자포럼](https://forums.developer.apple.com/forums/thread/769432)