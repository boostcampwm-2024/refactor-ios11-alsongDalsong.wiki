## 🚨 문제 상황

- 리팩토링 프로젝트를 진행하다보니 사용되지 않고 있는 코드를 발견하였고, 이것을 어떻게 찾을 수 있을까 고민하게 되었습니다.

## 💡 분석 툴 사용

### [Periphery](https://github.com/peripheryapp/periphery)

- 사용하지 않는 코드들을 분석해주는 프로그램을 찾게 되었습니다.

<img width="800" src="https://github.com/user-attachments/assets/e7f0bbe9-3732-41ac-8331-2bb81ff0b6ed" />

## 🚧 분석 진행

- `brew install periphery`를 통해 설치합니다.
- 해당 프로젝트 최상단 디렉토리에서 아래의 명령어를 실행했습니다.

```
periphery scan --project alsongDalsong.xcworkspace --schemes alsongDalsong --retain-assign-only-properties --verbose
```

<img width="1200" src="https://github.com/user-attachments/assets/c3993a7e-3e41-453e-9462-08f44be86b6a" />

###  Periphery의 분석 리스트

- `Unused Import Detection`: 사용되지 않는 import 문을 식별
- `Accessibility Analysis`: 접근성 변경 분석(예: public, internal, private 등)
- `Redundant Public Accessibility`: 불필요하게 public으로 선언된 코드 식별
- `Protocol Conformance Analysis`: 구현되지 않았거나 사용되지 않는 프로토콜 준수를 점검
- `Unused Parameter Analysis`: 함수나 메서드에서 사용되지 않는 매개변수를 식별
- `Property Analysis`: 선언된 속성 중 읽히거나 쓰이지 않은 속성을 식별

### 분석 과정

- 위의 `periphery scan` 명령어를 실행하니 뚝딱뚝딱 잘 실행됩니다.

<img width="1200" src="https://github.com/user-attachments/assets/06282a84-4950-45fb-a14c-cd9b631af8ee" />

- 아래와 같은 무수히 많은 👀 결과를 도출했습니다.

<img width="1200" src="https://github.com/user-attachments/assets/d2fc9244-4647-4ed5-8848-02e33f893940" />

### 분석 결과

#### 총 경고 개수: 171개
- 사용되지 않는 함수: 82개
- 사용되지 않는 프로퍼티: 58개
- 사용되지 않는 초기화 메서드: 16개
- 사용되지 않는 Enum, Struct: 4개
- 사용되지 않는 모듈 임포트: 11개

### 분석 결과 원본

```
[version] 3.0.1
[shell] swift -version
Apple Swift version 6.0.3 (swiftlang-6.0.3.1.10 clang-1600.0.30.1)
Target: arm64-apple-macosx15.0
* Inspecting project...
[shell] xcodebuild -version
Xcode 16.2
Build version 16C5032a
[xcode:workspace] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong.xcworkspace
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASLogKit/ASLogKit.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASContainer/ASContainer.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASContainer/ASContainer.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEncoder/ASEncoder.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASDecoder/ASDecoder.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASAudioKit/ASAudioKit.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASContainer/ASContainer.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASDecoder/ASDecoder.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEncoder/ASEncoder.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASMusicKit/ASMusicKit.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASContainer/ASContainer.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASDecoder/ASDecoder.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEncoder/ASEncoder.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASAudioKit/ASAudioKit.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASContainer/ASContainer.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASMusicKit/ASMusicKit.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASContainer/ASContainer.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASContainer/ASContainer.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEncoder/ASEncoder.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASDecoder/ASDecoder.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASDecoder/ASDecoder.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEncoder/ASEncoder.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASContainer/ASContainer.xcodeproj
[xcode:project] Loading /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity.xcodeproj
[shell] xcodebuild -workspace '/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong.xcworkspace' -list -json
[configuration:begin]
project: alsongDalsong.xcworkspace
retain_assign_only_properties: true
schemes:
- alsongDalsong
verbose: true
[configuration:end]
* Building alsongDalsong...
[shell] xcodebuild -workspace '/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong.xcworkspace' -scheme 'alsongDalsong' -parallelizeTargets -derivedDataPath '/Users/hyunjun/Library/Caches/com.github.peripheryapp/DerivedData-44b7feb4-4878b771-4878b771' -quiet build-for-testing CODE_SIGNING_ALLOWED="NO" ENABLE_BITCODE="NO" DEBUG_INFORMATION_FORMAT="dwarf" COMPILER_INDEX_STORE_ENABLE="YES" INDEX_ENABLE_DATA_STORE="YES"
* Indexing...
[index] Reading /Users/hyunjun/Library/Caches/com.github.peripheryapp/DerivedData-44b7feb4-4878b771-4878b771/Index.noindex/DataStore
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit/Core/Source/DiskCache.swift (ASCacheKit) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SelectMusic/ASMusicItemCell.swift (alsongDalsong) (0.004s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SelectMusic/SelectMusicView.swift (alsongDalsong) (0.005s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Lobby/LobbyViewModel.swift (alsongDalsong) (0.006s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/WaveForm.swift (alsongDalsong) (0.007s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/GameStatusRepository.swift (ASRepository) (0.003s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Answer.swift (ASEntity) (0.003s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit/Core/Source/MemoryCache.swift (ASCacheKit) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Result/HummingResultViewModel.swift (alsongDalsong) (0.008s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/HummingResultRepository.swift (ASRepository) (0.008s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit/Core/Source/ASCacheManager.swift (ASCacheKit) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/SwiftUIComponents/ASButtonStyle.swift (alsongDalsong) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Result/MusicPanelView.swift (alsongDalsong) (0.007s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Protocols/RepositoryProtocols.swift (ASRepositoryProtocol) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Firebase/ASFirebaseAuth.swift (ASNetworkKit) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Result/HummingResultViewModel+Entity.swift (alsongDalsong) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Utils/AudioHelper.swift (alsongDalsong) (0.011s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Extensions/UIFont+.swift (alsongDalsong) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/SceneDelegate.swift (alsongDalsong) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/GuideLabel.swift (alsongDalsong) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/ASNetworkErrors.swift (ASNetworkKit) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit/CacheAssembly.swift (ASCacheKit) (0.000s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKitProtocol/DiskCacheManagerProtocol.swift (ASCacheKitProtocol) (0.000s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/ResourceEndpoint.swift (ASNetworkKit) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Extensions/UIViewController+present.swift (alsongDalsong) (0.000s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Result/HummingResultViewController.swift (alsongDalsong) (0.005s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit/Core/Extension/String+Encrypt.swift (ASCacheKit) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Firebase/ASFirebaseDatabase.swift (ASNetworkKit) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/Alert/SingleButtonAlertController.swift (alsongDalsong) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/RequestBuilder.swift (ASNetworkKit) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/WaveFormWrapper.swift (alsongDalsong) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKitProtocol/CacheOption.swift (ASCacheKitProtocol) (0.000s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Mode.swift (ASEntity) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Protocols/ASFirebaseDatabaseProtocol.swift (ASNetworkKit) (0.000s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASLogKit/ASLogKit/Logger.swift (ASLogKit) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Game/GameNavigationController.swift (alsongDalsong) (0.005s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASAudioKit/ASAudioAnalyzer.swift (ASAudioKit) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Protocols/ASFirebaseStorageProtocol.swift (ASNetworkKit) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Player.swift (ASEntity) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/FirebaseEndpoint.swift (ASNetworkKit) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Room.swift (ASEntity) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/ProgressBar.swift (alsongDalsong) (0.004s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASMusicKit/ASMusicKit/CGColor+Hex.swift (ASMusicKit) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Utils/Debouncer.swift (alsongDalsong) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Onboarding/OnboardingViewModel.swift (alsongDalsong) (0.003s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SubmitAnswer/SubmitAnswerViewController.swift (alsongDalsong) (0.009s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Loading/LoadingViewController.swift (alsongDalsong) (0.006s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEncoder/ASEncoder/ASEncoder.swift (ASEncoder) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/ASTextField.swift (alsongDalsong) (0.004s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/MusicPanel/MusicPanel.swift (alsongDalsong) (0.011s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/ASRefreshButton.swift (alsongDalsong) (0.003s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/NicknamePanel.swift (alsongDalsong) (0.008s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/HTTPMethod.swift (ASNetworkKit) (0.000s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Loading/LoadingViewModel.swift (alsongDalsong) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Result/HummingResultTableViewDiffableDataSource.swift (alsongDalsong) (0.003s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/AnswersRepository.swift (ASRepository) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Music.swift (ASEntity) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SelectMusic/SelectMusicViewController.swift (alsongDalsong) (0.009s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/RepsotioryAssembly.swift (ASRepository) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/SwiftUIComponents/ProfileView.swift (alsongDalsong) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/DataDownloadRepository.swift (ASRepository) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Extensions/Font+.swift (alsongDalsong) (0.000s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Rehumming/RehummingView.swift (alsongDalsong) (0.008s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Firebase/ASFirebaseStorage.swift (ASNetworkKit) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/SpeechBubbleCell.swift (alsongDalsong) (0.006s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/ASPanel.swift (alsongDalsong) (0.003s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASMusicKit/ASMusicKit/ASMusicAPI.swift (ASMusicKit) (0.004s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/SubmitsRepository.swift (ASRepository) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Protocols/MainRepositoryProtocol.swift (ASRepositoryProtocol) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/SwiftUIComponents/ModeView.swift (alsongDalsong) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Protocols/URLSessionProtocol.swift (ASNetworkKit) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/SwiftUIComponents/SnapperView.swift (alsongDalsong) (0.005s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/SelectedRecordsRepository.swift (ASRepository) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/MainRepository.swift (ASRepository) (0.006s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/GameStateRepository.swift (ASRepository) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Rehumming/RehummingViewModel.swift (alsongDalsong) (0.003s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASDecoder/ASDecoder/ASDecoder.swift (ASDecoder) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Endpoint.swift (ASNetworkKit) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/Alert/DefaultAlertController.swift (alsongDalsong) (0.003s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/ASNetworkManager.swift (ASNetworkKit) (0.003s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/Alert/InputAlertController.swift (alsongDalsong) (0.005s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/Alert/LoadingAlertController.swift (alsongDalsong) (0.004s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Extensions/UIImage+Flip.swift (alsongDalsong) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SubmitAnswer/SubmitAnswerViewModel.swift (alsongDalsong) (0.006s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RoomInfoRepository.swift (ASRepository) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/GameState.swift (ASEntity) (0.003s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/RecordingPanel/RecordingPanelViewModel.swift (alsongDalsong) (0.004s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Status.swift (ASEntity) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Humming/HummingViewModel.swift (alsongDalsong) (0.005s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Guide/GuideViewController.swift (alsongDalsong) (0.007s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/ASButton.swift (alsongDalsong) (0.007s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/MusicPanel/MusicPanelViewModel.swift (alsongDalsong) (0.006s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASAudioKit/ASAudioKit/ASAudioRecorder/ASAudioRecorder.swift (ASAudioKit) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Lobby/LobbyView.swift (alsongDalsong) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Record.swift (ASEntity) (0.005s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Lobby/LobbyViewController.swift (alsongDalsong) (0.005s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/AvatarRepository.swift (ASRepository) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Protocols/ASFirebaseAuthProtocol.swift (ASNetworkKit) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/HTTPContentType.swift (ASNetworkKit) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/CornerImageView.swift (alsongDalsong) (0.004s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Utils/NickNameGenerator.swift (alsongDalsong) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Protocols/ASNetworkManagerProtocol.swift (ASNetworkKit) (0.000s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Playlist.swift (ASEntity) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SubmitAnswer/SelectAnswerView.swift (alsongDalsong) (0.003s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/RecordingPanel/RecordingPanel.swift (alsongDalsong) (0.006s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Extensions/Color+Hex.swift (alsongDalsong) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKitProtocol/CacheManagerProtocol.swift (ASCacheKitProtocol) (0.000s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/PlayersRepository.swift (ASRepository) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SelectMusic/SelectMusicViewModel.swift (alsongDalsong) (0.005s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Extensions/UIColor+Hex.swift (alsongDalsong) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Extensions/CGColor+.swift (alsongDalsong) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Extensions/String+.swift (alsongDalsong) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/AppDelegate.swift (alsongDalsong) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/ASAvatarCircleView.swift (alsongDalsong) (0.005s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASContainer/ASContainer/DIContainer.swift (ASContainer) (0.003s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Onboarding/OnboardingViewController.swift (alsongDalsong) (0.011s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/RecordingPanel/AudioButtonState.swift (alsongDalsong) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASAudioKit/ASAudioKit/ASAudioPlayer/ASAudioPlayer.swift (ASAudioKit) (0.004s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/Alert/ASAlertController.swift (alsongDalsong) (0.011s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKitProtocol/MemoryCacheManagerProtocol.swift (ASCacheKitProtocol) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Extensions/UIView+.swift (alsongDalsong) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Humming/HummingView.swift (alsongDalsong) (0.010s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RecordsRepository.swift (ASRepository) (0.002s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/NetworkAssembly.swift (ASNetworkKit) (0.000s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RoomActionRepository.swift (ASRepository) (0.003s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/SubmissionStatusView.swift (alsongDalsong) (0.004s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SelectMusic/ASSearchBar.swift (alsongDalsong) (0.001s)
[index:swift:phase:one] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/MusicPanel/ASMusicPlayerView.swift (alsongDalsong) (0.006s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit/Core/Source/DiskCache.swift (ASCacheKit) (0.011s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SelectMusic/ASMusicItemCell.swift (alsongDalsong) (0.011s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SelectMusic/SelectMusicView.swift (alsongDalsong) (0.012s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/WaveForm.swift (alsongDalsong) (0.013s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Lobby/LobbyViewModel.swift (alsongDalsong) (0.013s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Answer.swift (ASEntity) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit/Core/Source/MemoryCache.swift (ASCacheKit) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/GameStatusRepository.swift (ASRepository) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Result/MusicPanelView.swift (alsongDalsong) (0.003s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/HummingResultRepository.swift (ASRepository) (0.014s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Result/HummingResultViewModel.swift (alsongDalsong) (0.014s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/SwiftUIComponents/ASButtonStyle.swift (alsongDalsong) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit/Core/Source/ASCacheManager.swift (ASCacheKit) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Result/HummingResultViewModel+Entity.swift (alsongDalsong) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Firebase/ASFirebaseAuth.swift (ASNetworkKit) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Utils/AudioHelper.swift (alsongDalsong) (0.016s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/SceneDelegate.swift (alsongDalsong) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/GuideLabel.swift (alsongDalsong) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Extensions/UIFont+.swift (alsongDalsong) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/ASNetworkErrors.swift (ASNetworkKit) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/ResourceEndpoint.swift (ASNetworkKit) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/Alert/SingleButtonAlertController.swift (alsongDalsong) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit/CacheAssembly.swift (ASCacheKit) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Extensions/UIViewController+present.swift (alsongDalsong) (0.000s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKitProtocol/DiskCacheManagerProtocol.swift (ASCacheKitProtocol) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Result/HummingResultViewController.swift (alsongDalsong) (0.004s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit/Core/Extension/String+Encrypt.swift (ASCacheKit) (0.000s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/RequestBuilder.swift (ASNetworkKit) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/WaveFormWrapper.swift (alsongDalsong) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Firebase/ASFirebaseDatabase.swift (ASNetworkKit) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKitProtocol/CacheOption.swift (ASCacheKitProtocol) (0.000s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Mode.swift (ASEntity) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Protocols/RepositoryProtocols.swift (ASRepositoryProtocol) (0.006s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Protocols/ASFirebaseDatabaseProtocol.swift (ASNetworkKit) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASAudioKit/ASAudioAnalyzer.swift (ASAudioKit) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Protocols/ASFirebaseStorageProtocol.swift (ASNetworkKit) (0.000s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Game/GameNavigationController.swift (alsongDalsong) (0.005s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASLogKit/ASLogKit/Logger.swift (ASLogKit) (0.004s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/MusicPanel/MusicPanel.swift (alsongDalsong) (0.005s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Player.swift (ASEntity) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Room.swift (ASEntity) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/FirebaseEndpoint.swift (ASNetworkKit) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SubmitAnswer/SubmitAnswerViewController.swift (alsongDalsong) (0.005s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/ProgressBar.swift (alsongDalsong) (0.003s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASMusicKit/ASMusicKit/CGColor+Hex.swift (ASMusicKit) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Utils/Debouncer.swift (alsongDalsong) (0.000s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Onboarding/OnboardingViewModel.swift (alsongDalsong) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEncoder/ASEncoder/ASEncoder.swift (ASEncoder) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/ASTextField.swift (alsongDalsong) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Loading/LoadingViewController.swift (alsongDalsong) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/NicknamePanel.swift (alsongDalsong) (0.003s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/ASRefreshButton.swift (alsongDalsong) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Loading/LoadingViewModel.swift (alsongDalsong) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/HTTPMethod.swift (ASNetworkKit) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Result/HummingResultTableViewDiffableDataSource.swift (alsongDalsong) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SelectMusic/SelectMusicViewController.swift (alsongDalsong) (0.003s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Rehumming/RehummingView.swift (alsongDalsong) (0.003s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/AnswersRepository.swift (ASRepository) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Music.swift (ASEntity) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/DataDownloadRepository.swift (ASRepository) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/RepsotioryAssembly.swift (ASRepository) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/ASPanel.swift (alsongDalsong) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Extensions/Font+.swift (alsongDalsong) (0.000s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/SwiftUIComponents/SnapperView.swift (alsongDalsong) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/SwiftUIComponents/ProfileView.swift (alsongDalsong) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/SpeechBubbleCell.swift (alsongDalsong) (0.004s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Firebase/ASFirebaseStorage.swift (ASNetworkKit) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Protocols/MainRepositoryProtocol.swift (ASRepositoryProtocol) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Protocols/URLSessionProtocol.swift (ASNetworkKit) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/SwiftUIComponents/ModeView.swift (alsongDalsong) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASMusicKit/ASMusicKit/ASMusicAPI.swift (ASMusicKit) (0.003s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/SubmitsRepository.swift (ASRepository) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/MainRepository.swift (ASRepository) (0.004s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/GameStateRepository.swift (ASRepository) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/SelectedRecordsRepository.swift (ASRepository) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASDecoder/ASDecoder/ASDecoder.swift (ASDecoder) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Rehumming/RehummingViewModel.swift (alsongDalsong) (0.003s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Endpoint.swift (ASNetworkKit) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/Alert/InputAlertController.swift (alsongDalsong) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/Alert/LoadingAlertController.swift (alsongDalsong) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/Alert/DefaultAlertController.swift (alsongDalsong) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Extensions/UIImage+Flip.swift (alsongDalsong) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/ASNetworkManager.swift (ASNetworkKit) (0.003s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SubmitAnswer/SubmitAnswerViewModel.swift (alsongDalsong) (0.004s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Guide/GuideViewController.swift (alsongDalsong) (0.003s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/RecordingPanel/RecordingPanelViewModel.swift (alsongDalsong) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RoomInfoRepository.swift (ASRepository) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Humming/HummingViewModel.swift (alsongDalsong) (0.003s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/GameState.swift (ASEntity) (0.003s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Status.swift (ASEntity) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/MusicPanel/MusicPanelViewModel.swift (alsongDalsong) (0.003s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/ASButton.swift (alsongDalsong) (0.004s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASAudioKit/ASAudioKit/ASAudioRecorder/ASAudioRecorder.swift (ASAudioKit) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Lobby/LobbyView.swift (alsongDalsong) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Record.swift (ASEntity) (0.003s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/AvatarRepository.swift (ASRepository) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Protocols/ASFirebaseAuthProtocol.swift (ASNetworkKit) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/CornerImageView.swift (alsongDalsong) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/HTTPContentType.swift (ASNetworkKit) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Lobby/LobbyViewController.swift (alsongDalsong) (0.004s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SubmitAnswer/SelectAnswerView.swift (alsongDalsong) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Utils/NickNameGenerator.swift (alsongDalsong) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Protocols/ASNetworkManagerProtocol.swift (ASNetworkKit) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/RecordingPanel/RecordingPanel.swift (alsongDalsong) (0.004s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Playlist.swift (ASEntity) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Extensions/Color+Hex.swift (alsongDalsong) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKitProtocol/CacheManagerProtocol.swift (ASCacheKitProtocol) (0.000s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Extensions/String+.swift (alsongDalsong) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/PlayersRepository.swift (ASRepository) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Extensions/UIColor+Hex.swift (alsongDalsong) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/ASAvatarCircleView.swift (alsongDalsong) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Extensions/CGColor+.swift (alsongDalsong) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Onboarding/OnboardingViewController.swift (alsongDalsong) (0.007s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Humming/HummingView.swift (alsongDalsong) (0.004s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/AppDelegate.swift (alsongDalsong) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SelectMusic/SelectMusicViewModel.swift (alsongDalsong) (0.005s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/RecordingPanel/AudioButtonState.swift (alsongDalsong) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/Alert/ASAlertController.swift (alsongDalsong) (0.007s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Extensions/UIView+.swift (alsongDalsong) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASAudioKit/ASAudioKit/ASAudioPlayer/ASAudioPlayer.swift (ASAudioKit) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKitProtocol/MemoryCacheManagerProtocol.swift (ASCacheKitProtocol) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/SubmissionStatusView.swift (alsongDalsong) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SelectMusic/ASSearchBar.swift (alsongDalsong) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/NetworkAssembly.swift (ASNetworkKit) (0.001s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASContainer/ASContainer/DIContainer.swift (ASContainer) (0.003s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RoomActionRepository.swift (ASRepository) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RecordsRepository.swift (ASRepository) (0.002s)
[index:swift:phase:two] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/MusicPanel/ASMusicPlayerView.swift (alsongDalsong) (0.005s)
[index:infoplist] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASFirebaseDemo/Resources/Info.plist (0.000s)
[index:infoplist] /Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Resources/Info.plist (0.000s)
* Analyzing...
[mutator:run] UnusedImportMarker (0.007s)
[mutator:run] AccessibilityCascader (0.000s)
[mutator:run] ObjCAccessibleRetainer (0.000s)
[mutator:run] RedundantExplicitPublicAccessibilityMarker (0.001s)
[mutator:run] GenericClassAndStructConstructorReferenceBuilder (0.000s)
[mutator:run] ExtensionReferenceBuilder (0.000s)
[mutator:run] CodingKeyEnumReferenceBuilder (0.000s)
[mutator:run] ProtocolExtensionReferenceBuilder (0.000s)
[mutator:run] ProtocolConformanceReferenceBuilder (0.001s)
[mutator:run] ExternalTypeProtocolConformanceReferenceRemover (0.000s)
[mutator:run] ComplexPropertyAccessorReferenceBuilder (0.001s)
[mutator:run] EnumCaseReferenceBuilder (0.000s)
[mutator:run] DynamicMemberLookupReferenceBuilder (0.000s)
[mutator:run] DefaultConstructorReferenceBuilder (0.000s)
[mutator:run] StructImplicitInitializerReferenceBuilder (0.001s)
[mutator:run] UnusedParameterRetainer (0.000s)
[mutator:run] AssetReferenceRetainer (0.000s)
[mutator:run] EntryPointAttributeRetainer (0.000s)
[mutator:run] PubliclyAccessibleRetainer (0.000s)
[mutator:run] XCTestRetainer (0.000s)
[mutator:run] SwiftTestingRetainer (0.000s)
[mutator:run] SwiftUIRetainer (0.000s)
[mutator:run] StringInterpolationAppendInterpolationRetainer (0.000s)
[mutator:run] PropertyWrapperRetainer (0.000s)
[mutator:run] ResultBuilderRetainer (0.000s)
[mutator:run] CodablePropertyRetainer (0.000s)
[mutator:run] ExternalOverrideRetainer (0.000s)
[mutator:run] AncestralReferenceEliminator (0.004s)
[mutator:run] AssignOnlyPropertyReferenceEliminator (0.000s)
[mutator:run] UsedDeclarationMarker (0.005s)
[mutator:run] RedundantProtocolMarker (0.000s)

/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASAudioKit/ASAudioKit/ASAudioPlayer/ASAudioPlayer.swift:54:17: warning: Function 'getCurrentTime()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASAudioKit/ASAudioKit/ASAudioPlayer/ASAudioPlayer.swift:59:17: warning: Function 'getDuration(data:)' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASAudioKit/ASAudioKit/ASAudioPlayer/ASAudioPlayer.swift:70:17: warning: Function 'updateMeters()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASAudioKit/ASAudioKit/ASAudioPlayer/ASAudioPlayer.swift:75:17: warning: Function 'getAveragePower()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASAudioKit/ASAudioKit/ASAudioRecorder/ASAudioRecorder.swift:63:17: warning: Function 'getCurrentTime()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit/Core/Source/ASCacheManager.swift:4:15: warning: Struct 'ASCacheManager' is declared public, but not used outside of ASCacheKit
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit/Core/Source/ASCacheManager.swift:5:16: warning: Property 'memoryCache' is declared public, but not used outside of ASCacheKit
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit/Core/Source/ASCacheManager.swift:6:16: warning: Property 'diskCache' is declared public, but not used outside of ASCacheKit
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit/Core/Source/ASCacheManager.swift:8:12: warning: Initializer 'init()' is declared public, but not used outside of ASCacheKit
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit/Core/Source/ASCacheManager.swift:13:12: warning: Initializer 'init(memoryCache:diskCache:)' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit/Core/Source/ASCacheManager.swift:18:17: warning: Function 'loadCache(from:cacheOption:)' is declared public, but not used outside of ASCacheKit
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit/Core/Source/ASCacheManager.swift:23:17: warning: Function 'saveCache(withKey:data:cacheOption:)' is declared public, but not used outside of ASCacheKit
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit/Core/Source/ASCacheManager.swift:68:17: warning: Function 'clearMemoryCache()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit/Core/Source/ASCacheManager.swift:72:17: warning: Function 'clearDiskCache()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit/Core/Source/DiskCache.swift:30:10: warning: Function 'clearCache()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKit/Core/Source/MemoryCache.swift:15:10: warning: Function 'clearCache()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKitProtocol/DiskCacheManagerProtocol.swift:6:10: warning: Function 'clearCache()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASCacheKit/ASCacheKitProtocol/MemoryCacheManagerProtocol.swift:6:10: warning: Function 'clearCache()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASContainer/ASContainer/DIContainer.swift:3:10: warning: Function 'register(_:_:)' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASContainer/ASContainer/DIContainer.swift:28:17: warning: Function 'register(_:_:)' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASDecoder/ASDecoder/ASDecoder.swift:12:24: warning: Function 'handleResponse(result:)' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Answer.swift:19:23: warning: Property 'answerStub2' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Answer.swift:22:23: warning: Property 'answerStub3' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Answer.swift:25:23: warning: Property 'answerStub4' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/GameState.swift:72:18: warning: Function 'resolveHarmonyViewType(status:)' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/GameState.swift:76:18: warning: Function 'resolveSyncViewType(status:)' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/GameState.swift:80:18: warning: Function 'resolveInstantViewType(status:)' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/GameState.swift:84:18: warning: Function 'resolveTTSViewType(status:)' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Music.swift:9:16: warning: Property 'lyrics' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Music.swift:37:23: warning: Property 'musicStub2' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Music.swift:38:23: warning: Property 'musicStub3' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Music.swift:39:23: warning: Property 'musicStub4' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Player.swift:27:23: warning: Property 'playerStub2' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Player.swift:28:23: warning: Property 'playerStub3' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Player.swift:29:23: warning: Property 'playerStub4' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Playlist.swift:4:16: warning: Property 'artworkUrl' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Playlist.swift:5:16: warning: Property 'title' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Record.swift:8:12: warning: Initializer 'init(player:recordOrder:fileUrl:)' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Record.swift:16:24: warning: Property 'stubm4aData' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Record.swift:20:23: warning: Property 'recordStub1_1' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Record.swift:21:23: warning: Property 'recordStub1_2' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Record.swift:22:23: warning: Property 'recordStub1_3' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Record.swift:23:23: warning: Property 'recordStub2_1' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Record.swift:24:23: warning: Property 'recordStub2_2' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Record.swift:25:23: warning: Property 'recordStub2_3' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Record.swift:26:23: warning: Property 'recordStub3_1' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Record.swift:27:23: warning: Property 'recordStub3_2' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Record.swift:28:23: warning: Property 'recordStub3_3' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Record.swift:29:23: warning: Property 'recordStub4_1' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Record.swift:30:23: warning: Property 'recordStub4_2' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Record.swift:31:23: warning: Property 'recordStub4_3' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASEntity/ASEntity/Room.swift:17:12: warning: Initializer 'init(number:host:players:mode:round:status:recordOrder:records:answers:dueTime:selectedRecords:submits:)' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASLogKit/ASLogKit/Logger.swift:13:24: warning: Function 'info(_:separator:terminator:)' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASLogKit/ASLogKit/Logger.swift:17:24: warning: Function 'warning(_:separator:terminator:)' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASLogKit/ASLogKit/Logger.swift:25:24: warning: Function 'critical(_:separator:terminator:)' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASMusicKit/ASMusicKit/ASMusicAPI.swift:99:13: warning: Enum 'ASMusicError' is declared public, but not used outside of ASMusicKit
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/ASNetworkManager.swift:4:15: warning: Struct 'ASNetworkManager' is declared public, but not used outside of ASNetworkKit
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/ASNetworkManager.swift:8:12: warning: Initializer 'init(urlSession:cacheManager:)' is declared public, but not used outside of ASNetworkKit
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/ASNetworkManager.swift:14:17: warning: Function 'sendRequest(to:type:body:option:)' is declared public, but not used outside of ASNetworkKit
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Firebase/ASFirebaseDatabase.swift:5:20: warning: Class 'ASFirebaseDatabase' is declared public, but not used outside of ASNetworkKit
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Firebase/ASFirebaseDatabase.swift:10:17: warning: Function 'addRoomListener(roomNumber:)' is declared public, but not used outside of ASNetworkKit
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Firebase/ASFirebaseDatabase.swift:33:17: warning: Function 'removeRoomListener()' is declared public, but not used outside of ASNetworkKit
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Firebase/ASFirebaseStorage.swift:4:20: warning: Class 'ASFirebaseStorage' is declared public, but not used outside of ASNetworkKit
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Firebase/ASFirebaseStorage.swift:7:17: warning: Function 'getAvatarUrls()' is declared public, but not used outside of ASNetworkKit
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/FirebaseEndpoint.swift:63:10: warning: Function 'test(body:)' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/FirebaseEndpoint.swift:68:10: warning: Function 'fetchAllAvatarURLs()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Protocols/ASFirebaseAuthProtocol.swift:1:1: warning: Imported module 'ASEntity' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASNetworkKit/ASNetworkKit/Protocols/URLSessionProtocol.swift:4:10: warning: Function 'data(from:)' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Protocols/MainRepositoryProtocol.swift:17:9: warning: Property 'selectedRecords' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Protocols/RepositoryProtocols.swift:14:10: warning: Function 'getRound()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Protocols/RepositoryProtocols.swift:27:10: warning: Function 'getRecords()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Protocols/RepositoryProtocols.swift:36:10: warning: Function 'getRecordOrder()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Protocols/RepositoryProtocols.swift:40:10: warning: Function 'getSelectedRecords()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Protocols/RepositoryProtocols.swift:44:10: warning: Function 'getSubmits()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/AnswersRepository.swift:9:20: warning: Class 'AnswersRepository' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/AnswersRepository.swift:12:12: warning: Initializer 'init(mainRepository:networkManager:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/AnswersRepository.swift:17:17: warning: Function 'getAnswers()' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/AnswersRepository.swift:24:17: warning: Function 'getAnswersCount()' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/AnswersRepository.swift:32:17: warning: Function 'getMyAnswer()' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/AnswersRepository.swift:47:17: warning: Function 'submitMusic(answer:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/AvatarRepository.swift:6:20: warning: Class 'AvatarRepository' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/AvatarRepository.swift:10:12: warning: Initializer 'init(storageManager:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/AvatarRepository.swift:16:17: warning: Function 'getAvatarUrls()' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/DataDownloadRepository.swift:4:20: warning: Class 'DataDownloadRepository' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/DataDownloadRepository.swift:7:12: warning: Initializer 'init(networkManager:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/DataDownloadRepository.swift:11:17: warning: Function 'downloadData(url:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/GameStateRepository.swift:6:20: warning: Class 'GameStateRepository' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/GameStateRepository.swift:9:12: warning: Initializer 'init(mainRepository:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/GameStateRepository.swift:13:17: warning: Function 'getGameState()' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/GameStatusRepository.swift:6:20: warning: Class 'GameStatusRepository' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/GameStatusRepository.swift:9:12: warning: Initializer 'init(mainRepository:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/GameStatusRepository.swift:13:17: warning: Function 'getStatus()' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/GameStatusRepository.swift:19:17: warning: Function 'getRound()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/GameStatusRepository.swift:26:17: warning: Function 'getRecordOrder()' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/GameStatusRepository.swift:33:17: warning: Function 'getDueTime()' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/HummingResultRepository.swift:7:20: warning: Class 'HummingResultRepository' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/HummingResultRepository.swift:12:12: warning: Initializer 'init(storageManager:networkManager:mainRepository:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/HummingResultRepository.swift:22:17: warning: Function 'getResult()' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/HummingResultRepository.swift:74:20: warning: Class 'LocalHummingResultRepository' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/MainRepository.swift:2:1: warning: Imported module 'ASEncoder' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/MainRepository.swift:10:20: warning: Class 'MainRepository' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/MainRepository.swift:11:16: warning: Property 'myId' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/MainRepository.swift:12:16: warning: Property 'number' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/MainRepository.swift:13:16: warning: Property 'host' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/MainRepository.swift:14:16: warning: Property 'players' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/MainRepository.swift:15:16: warning: Property 'mode' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/MainRepository.swift:16:16: warning: Property 'round' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/MainRepository.swift:17:16: warning: Property 'status' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/MainRepository.swift:18:16: warning: Property 'recordOrder' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/MainRepository.swift:19:16: warning: Property 'answers' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/MainRepository.swift:20:16: warning: Property 'dueTime' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/MainRepository.swift:21:16: warning: Property 'submits' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/MainRepository.swift:22:16: warning: Property 'records' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/MainRepository.swift:23:16: warning: Property 'selectedRecords' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/MainRepository.swift:29:12: warning: Initializer 'init(databaseManager:networkManager:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/MainRepository.swift:34:17: warning: Function 'connectRoom(roomNumber:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/MainRepository.swift:63:17: warning: Function 'disconnectRoom()' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/MainRepository.swift:89:17: warning: Function 'postRecording(_:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/MainRepository.swift:106:17: warning: Function 'postResetGame()' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/PlayersRepository.swift:7:20: warning: Class 'PlayersRepository' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/PlayersRepository.swift:11:12: warning: Initializer 'init(mainRepository:firebaseAuthManager:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/PlayersRepository.swift:17:17: warning: Function 'getPlayers()' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/PlayersRepository.swift:24:17: warning: Function 'getPlayersCount()' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/PlayersRepository.swift:32:17: warning: Function 'getHost()' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/PlayersRepository.swift:39:17: warning: Function 'isHost()' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RecordsRepository.swift:7:20: warning: Class 'RecordsRepository' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RecordsRepository.swift:10:12: warning: Initializer 'init(mainRepository:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RecordsRepository.swift:14:17: warning: Function 'getRecords()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RecordsRepository.swift:21:17: warning: Function 'getRecordsCount(on:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RecordsRepository.swift:33:17: warning: Function 'getHumming(on:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RecordsRepository.swift:49:17: warning: Function 'uploadRecording(_:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RoomActionRepository.swift:7:20: warning: Class 'RoomActionRepository' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RoomActionRepository.swift:12:12: warning: Initializer 'init(mainRepository:authManager:networkManager:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RoomActionRepository.swift:22:17: warning: Function 'createRoom(nickname:avatar:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RoomActionRepository.swift:34:17: warning: Function 'joinRoom(nickname:avatar:roomNumber:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RoomActionRepository.swift:46:17: warning: Function 'leaveRoom()' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RoomActionRepository.swift:52:17: warning: Function 'startGame(roomNumber:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RoomActionRepository.swift:63:17: warning: Function 'changeMode(roomNumber:mode:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RoomActionRepository.swift:74:17: warning: Function 'changeRecordOrder(roomNumber:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RoomActionRepository.swift:85:17: warning: Function 'resetGame()' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RoomInfoRepository.swift:6:20: warning: Class 'RoomInfoRepository' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RoomInfoRepository.swift:9:12: warning: Initializer 'init(mainRepository:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RoomInfoRepository.swift:13:17: warning: Function 'getRoomNumber()' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RoomInfoRepository.swift:20:17: warning: Function 'getMode()' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/RoomInfoRepository.swift:27:17: warning: Function 'getRecordOrder()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/SelectedRecordsRepository.swift:3:1: warning: Imported module 'ASEntity' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/SelectedRecordsRepository.swift:6:20: warning: Class 'SelectedRecordsRepository' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/SelectedRecordsRepository.swift:9:12: warning: Initializer 'init(mainRepository:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/SelectedRecordsRepository.swift:13:17: warning: Function 'getSelectedRecords()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/SubmitsRepository.swift:9:20: warning: Class 'SubmitsRepository' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/SubmitsRepository.swift:13:12: warning: Initializer 'init(mainRepository:networkManager:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/SubmitsRepository.swift:18:17: warning: Function 'getSubmits()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/SubmitsRepository.swift:25:17: warning: Function 'getSubmitsCount()' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/ASRepository/ASRepository/Repositories/SubmitsRepository.swift:33:17: warning: Function 'submitAnswer(answer:)' is declared public, but not used outside of ASRepository
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/SpeechBubbleCell.swift:1:1: warning: Imported module 'ASEntity' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/ASAvatarCircleView.swift:3:1: warning: Imported module 'ASCacheKit' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/ASAvatarCircleView.swift:4:1: warning: Imported module 'ASNetworkKit' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/ASButton.swift:153:8: warning: Struct 'ASButtonWrapper' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/ASPanel.swift:13:10: warning: Function 'updateBackgroundColor(_:)' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/Alert/ASAlertController.swift:136:6: warning: Enum 'ASAlertStyle' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/GuideLabel.swift:17:10: warning: Function 'setText(_:)' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/WaveForm.swift:12:25: warning: Function 'awakeFromNib()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Components/UIKitComponents/WaveForm.swift:109:14: warning: Enum case 'RTL' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Extensions/CGColor+.swift:4:10: warning: Function 'toHex()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Game/GameNavigationController.swift:36:14: warning: Initializer 'init(coder:)' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Game/GameNavigationController.swift:280:18: warning: Function 'navigationToWaiting()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Lobby/LobbyViewModel.swift:18:20: warning: Property 'isGameStrted' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Onboarding/OnboardingViewController.swift:315:35: warning: Parameter 'notification' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Onboarding/OnboardingViewController.swift:321:40: warning: Parameter 'notification' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Result/HummingResultTableViewDiffableDataSource.swift:1:1: warning: Imported module 'ASEntity' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Result/HummingResultViewController.swift:1:1: warning: Imported module 'ASEntity' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Result/HummingResultViewModel.swift:30:9: warning: Property 'resultEnded' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/Result/MusicPanelView.swift:3:1: warning: Imported module 'ASEntity' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SubmitAnswer/SelectAnswerView.swift:1:1: warning: Imported module 'ASMusicKit' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SubmitAnswer/SubmitAnswerViewController.swift:14:17: warning: Property 'cancellables' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SubmitAnswer/SubmitAnswerViewModel.swift:16:33: warning: Property 'recordedData' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SubmitAnswer/SubmitAnswerViewModel.swift:17:33: warning: Property 'isRecording' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SubmitAnswer/SubmitAnswerViewModel.swift:81:44: warning: Parameter 'recordOrder' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SubmitAnswer/SubmitAnswerViewModel.swift:154:10: warning: Function 'startRecording()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SubmitAnswer/SubmitAnswerViewModel.swift:158:10: warning: Function 'togglePlayPause()' is unused
/Users/hyunjun/Desktop/refactor-ios11-alsongDalsong/alsongDalsong/alsongDalsong/alsongDalsong/Sources/Views/SubmitAnswer/SubmitAnswerViewModel.swift:164:10: warning: Function 'updateRecordedData(with:)' is unused
```