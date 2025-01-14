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
- 사용되지 않는 속성: 58개
- 사용되지 않는 init: 16개
- 사용되지 않는 Enum, Struct: 4개
- 사용되지 않는 import: 11개

## ♻️ 해결 방안

- 몇개를 확인해보니 Demo 앱에서 사용된 코드의 경우 감지되지 않아 실제 쓰는 코드보다 조금더 경고가 잡혔습니다.
- CI에 적용 및 경고 해결을 하면 될 것 같습니다.

## 🍎 참고

- `Xcode`에서도 아래와 같이 `Apple Clang - Warnings - All languages` 에서 체크하면 어느정도 찾아주지만 `Periphery`만큼은 못해주는 것 같습니다.

<img width="1681" alt="스크린샷 2025-01-14 21 47 40" src="https://github.com/user-attachments/assets/7a58b842-4627-4bc5-b58b-6e82ed7c4e58" />


