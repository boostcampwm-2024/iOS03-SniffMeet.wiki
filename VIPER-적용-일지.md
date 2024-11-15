
<img width="250" alt="회원가입 - 반려견 정보 입력 화면" src="https://github.com/user-attachments/assets/29b798fe-0d52-4480-92ab-888e94c2f128">

<img width="250" alt="프로필 사진과 닉네임 등록 화면" src="https://github.com/user-attachments/assets/597197d8-09c8-4ce3-8db5-9d3df21d6b1a">

두 화면은 반려동물 정보 입력 기능 화면을 가져온 것이다. 

위 두 화면은 다른 뷰이지만 동일한 interaction이 존재한다. 

이를 분리해서 생각해야 할지 동일하게 생각해야할지 고민이다. 

## 분리해서 생각할 시

화면 1 

- presenter: viewdidload, 화면 간 데이터 전달(입력된 반려견 정보), 화면전환
- view
- interactor

화면 2 

- presenter: viewdidload, saveDogInfo, didFailtoSaveDogInfo, didSaveDogInfo, DidFailToSaveDogInfo
- Interactor: savedogInfo
- view

화면 1에 대한 interactor가 존재하지 않는다.

사실 viewdidload도 필요하지 않다. → 초기 데이터 로드가 필요하지 않으므로 

router는 2개 필요할까? → 각각 router가