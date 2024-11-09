1. 메일 확인해보시고요 - 링크 눌러서 개발팀에 합류하세요 (이게 시간제한이 있으니 1단계는 미리 하는게 좋습니다)
2. Xcode 에서 로그인한 아이디로 다시 한 번 로그인 추가하시고 Xcode 재시작
3. 아이폰 / 아이패드 이름 변경하고
4. 프로젝트 번들 아이디 전달했던 것처럼 규칙대로 지정하고
5. 앱 사이닝 정보에서 `codesquad`팀 지정하고 기기 연결해서 실행보세요

여기까지 하고 나면 ✅ 이모지를 눌러주세요 🙂만약 특정 단계에서 실패하면 스레드로 알려주세요 (편집됨)

---

### 개요

OTA 방식으로 앱을 배포할 수 있는 방식 중 하나를 알아보자. 

URL를 통해 배포하는 방법에 대해서 소개하고자 한다. 

## 설명

URL을 통해서 서비스를 배포할 수 있게 도와주는 서비스 

- AppBox
- textApp.io
- Dropbox

### 방법

1. 애플 개발자 계정 준비하기 
2. 기기 등록하기 
    
    애플 개발자센터에서 Device 메뉴에서 + 를 눌러 추가할 수 있다. 
    
    기기의 [UUID를 확인](https://maaani.tistory.com/165)한다. UUID와 함께 ‘OOO의 iPhone’ 형식으로 이름을 등록한다. 
    <img width="1251" alt="image" src="https://github.com/user-attachments/assets/d7d37058-8c12-40ec-a86e-263927361b49">
 
3. 인증서를 발급한다. 
    
    Certificates 메뉴를 선택해서 인증서를 발급받는다. 
    
    이미 발급해주신 거 같다. 
    
4. 인증서 다운로드 
    
    업로드가 됬다면 우측 상단 Download 를 통해 .cer (인증서) 파일을 다운로드 받아놓는다.
    
    다운받은 cer 인증서 파일을 키체인 접근에 등록한다.
    
    ![image 1](https://github.com/user-attachments/assets/f103997e-638c-4501-bcc4-8e0ae2906bc1)

1. Identifiers를 발급한다. 
    
    메뉴에서 Identifiers 클릭 후 추가한다. 
    
2. 배포용 Provisioning Profile을 생성한다. 
    
    Distribution으로 옵션은 Ad Hoc를 선택합니다. (이 부분은 다시 점검 필요) 
    
    또한, App ID, Certificates, Device를 선택한다. 
    
    프로파일 이름을 명명하고 다운로드한다. 
    

---

다운로드 받은 파일을 빌드한다.

1. 다운로드한 프로파일에 대해서 배포 관련 설정을 추가한다. 
    1. Product > Archive 메뉴를 누른다. 
    2. Distribute App 선택한다. 
    3. 배포 방식 선택
        1.  App Store -> 앱스토어 / TestFlight 배포용
        2.  Ad Hoc -> 내부 테스터용 (UUID 로 Device 등록한 대상)
        3. Enterprise -> 내부 배포용 (이건 UUID Device 등록 안해도 됨 편함)
        4. Development -> 팀에 등록된 개발자들
    4. OTA installation 가능하게 선택한다. 
    5. URL들을 입력한다. 
    6. Certificate와 Profile이 배포용인지 다시 한번 확인한다. 

1. DropBox를 통해 파일을 업로드하고 URL을 생성한다. 
    1. 만들어진 ipa 파일과 manifest 파일을 함께 업로드한다. 
    2. 아래와 같은 형식으로 html을 만든다. 
        
        ```
        [https://서버주소/apps/](https://xn--hk3b17fwjz7w/apps/)
        <a href="itms-services://?action=download-
        manifest&url=https://서버주소/apps/manifest.plist">Download</a>
        ```
        

## Ref.

https://maaani.tistory.com/166?category=896811

https://maaani.tistory.com/167