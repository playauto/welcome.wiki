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
1. 상단 우측 자신의 사진 > Dropdown 메뉴에서 `Settings`
1. 좌측메뉴에서 `Security` 클릭
1. 나오는 화면 최상단 `Two-factor authentication` 을 `Enable` 처리
1. 모바일 앱 다운로드 또는 SMS 인증 선택 (SMS추천)
1. +82 (South Korea) 선택 후 자신의 휴대폰 번호 입력 (01099998888 일 경우 앞에 0 빼고 1099998888 입력)
1. 휴대폰으로 받은 인증코드 입력 
1. 리커버리용 비밀코드 사진 찍거나, 프린트 하거나, 별도로 잘 보관

## 2차 비밀번호를 PC에 적용하는 법
> 2차 인증 적용시에는 깃헙 홈페이지 로그인과 다르게 `CLI` 나 `개발툴`에서는 `ID` + `PublicToken` 를 사용 합니다.

### 토큰 발행 방법
1. 토큰 발행 방법 : github 자신 계정의 `Settings` > 좌측 메뉴 하단 > `Personal Access Tokens` > `Generate Token`.
1. 토큰 권한은 `repo` 에 접근 권한만 줘도 충분함 , 이름은 나중에 알아보기 쉽도록 잘 정함.
   > 발행시 보여지는 토큰키 값은 나중에 다시 볼 수 없습니다.  
1. (jetBrain계열) https://www.jetbrains.com/help/webstorm/2017.1/registering-github-account-in-webstorm.html 참고 해서 IDE 셋팅에서 github 으로 검색 > github 로그인 방법 (Auth Type) 을 Token 으로 바꾸고 조금 전 만든 토큰 입력
1. (VisualStudio 및 VS Code) 깃헙 사용시 보여지는 로그인 창에 ID + Token 으로 로그인 
1. 이후 동일 

