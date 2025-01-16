## 🚨 문제상황

알쏭달쏭은 영어를 지원하는 앱입니다. Localizable을 통해 현지화 비율을 확인해 보면 62%로 매우 높은 수치인 것을 확인할 수 있습니다.

하지만 코드를 살펴보니 SwiftUI를 제외하고 지역화가 가능한 문자열을 사용하고 있는 곳이 없었기에 실질적으로 번역되지 않고 있었습니다. 

![추가전](https://github.com/user-attachments/assets/57c473a0-2466-40f2-8e96-5f565cee4d54)

## 🔍 작업 과정

지역화가 가능한 문자열로 코드 리팩토링 후, 확인해보니 현지화 비율이 6%로 매우 낮다는 것을 확인할 수 있었습니다.

![6](https://github.com/user-attachments/assets/e078c13e-8c6d-4665-9e53-84d3bf1dd6f8)

모든 내용을 번역해 준 뒤 100%로 현지화 비율을 올릴 수 있었습니다.

![완료](https://github.com/user-attachments/assets/01e503aa-474a-4829-9978-882573f23447)
