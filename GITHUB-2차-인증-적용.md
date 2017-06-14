# Gibhub 2 Factor Authentication (2FA) 적용

## 개요
> github 계정의 보안 강화를 위해 2차 인증 장치를 적용한다.

### 장점
- 안전한 인증 

### 단점
- 로그인 시 마다 OTP(모바일앱 또는 SMS)를 통한 비번을 받아서 입력해야함
  - 새로운 브라우저 로그인 상황
  - 새로운 PC, IP 에서 로그인 등

## 적용 방법
1. github 로그인
2. 상단 우측 자신의 사진 > Dropdown 메뉴에서 Settings 
3. 좌측메뉴에서 Security 클릭
4. 나오는 화면 최상단 Two-factor authentication 을 Enable 처리
5. 모바일 앱 다운로드 또는 SMS 인증 선택 (SMS추천)
6. +82 (South Korea) 선택 후 자신의 휴대폰 번호 입력 (01099998888 일 경우 앞에 0 빼고 1099998888 입력)
7. 휴대폰으로 받은 인증코드 입력 
8. 리커버리용 비밀코드 사진 찍거나, 프린트 하거나, 별도로 잘 보관

## 2차 비밀번호를 PC에 적용하는 법
### Windows, Mac 공통 
1. https://b.luavis.kr/server/github-two-factor 참고

### webStorm, phpStorm 등 jetBrain IDE 계열  
1. ID/PW 인증 보다는 ID/Token 인증을 사용
2. 토큰 발행 방법 : github 자신 계정의 Settings > 좌측 메뉴 하단 > Personal Access Tokens > Generate Token.
3. 토큰 권한은 repo 에 접근 권한만 줘도 충분함 , 이름은 아무거나  
4. https://www.jetbrains.com/help/webstorm/2017.1/registering-github-account-in-webstorm.html 참고 해서 IDE 셋팅에서 github 으로 검색 > github 로그인 방법 (Auth Type) 을 Token 으로 바꾸고 조금 전 만든 토큰 입력
5. 이후 동일 

### Visual Studio 계열
1. 윈도용 깃헙 2차 인증 프로그램을 설치하면 알아서 깃헙 접근시 인증 전이면 알아서 창이 뜬다고 하나, 해보시고 필요하면 여기에 업데이트
 

