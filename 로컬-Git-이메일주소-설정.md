> **주의** 로컬 PC에 깃헙 설치후 깃헙에 사용하는 이메일 계정이 정상적으로 셋팅 되지 않으면, 깃헙 커밋시 알 수 없는 사람으로 보이는 문제가 있습니다.

- [이유](http://minsone.github.io/git/why-are-my-commits-linked-to-the-wrong-user)
- [해결방법](https://git-scm.com/book/ko/v1/%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0-Git-%EC%B5%9C%EC%B4%88-%EC%84%A4%EC%A0%95)

위 링크 글을 참고하신 후에, 설명 대로 개발자 머신에 이름과 이메일을 설정해 주세요. 

```shell
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
```

깃헙에 사용하는 이메일 주소와 일치시켜 주셔야 커밋을 누가 했는지 정확히 처리되므로 
반드시 설정 하시기 바라며, 이름은 깃헙 아이디로 하셔도 상관없으나 `이메일`은 반드시 깃헙에 등록한 이메일과 일치해야 합니다.

머신 별로 1회만 하시면 됩니다.

## 만약 기존에 이미 다른 이메일 주소로 커밋을 해 왔다면

깃헙 로그인 후 개인 프로필 설정에서 `E-mails` 로 이동하신 후, 기존에 커밋한 다른 이메일 주소를 추가하여 나의 이메일로 추가하시면 됩니다.
이 경우, 과거에 잘못된 이메일 주소도 본인으로 바로 잡을 수 있습니다.
