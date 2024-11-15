![회원가입 - 반려견 정보 입력 화면.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/776c7675-16bf-48e0-a079-b244584246c7/418f4aa4-8179-4605-a2be-6977edc12fcb/%E1%84%92%E1%85%AC%E1%84%8B%E1%85%AF%E1%86%AB%E1%84%80%E1%85%A1%E1%84%8B%E1%85%B5%E1%86%B8_-_%E1%84%87%E1%85%A1%E1%86%AB%E1%84%85%E1%85%A7%E1%84%80%E1%85%A7%E1%86%AB_%E1%84%8C%E1%85%A5%E1%86%BC%E1%84%87%E1%85%A9_%E1%84%8B%E1%85%B5%E1%86%B8%E1%84%85%E1%85%A7%E1%86%A8_%E1%84%92%E1%85%AA%E1%84%86%E1%85%A7%E1%86%AB.png)

![프로필 사진과 닉네임 등록 화면.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/776c7675-16bf-48e0-a079-b244584246c7/a71c0bea-a604-47aa-973d-aceee2f527c6/%E1%84%91%E1%85%B3%E1%84%85%E1%85%A9%E1%84%91%E1%85%B5%E1%86%AF_%E1%84%89%E1%85%A1%E1%84%8C%E1%85%B5%E1%86%AB%E1%84%80%E1%85%AA_%E1%84%82%E1%85%B5%E1%86%A8%E1%84%82%E1%85%A6%E1%84%8B%E1%85%B5%E1%86%B7_%E1%84%83%E1%85%B3%E1%86%BC%E1%84%85%E1%85%A9%E1%86%A8_%E1%84%92%E1%85%AA%E1%84%86%E1%85%A7%E1%86%AB.png)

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