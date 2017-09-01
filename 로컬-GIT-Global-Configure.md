> 로컬 PC에 깃헙 설치후 깃헙에 사용하는 이름/이메일 셋팅이 제대로 안되면
> 깃헙 커밋시 다른 사람으로 보이는 문제가 있습니다.

이유: http://minsone.github.io/git/why-are-my-commits-linked-to-the-wrong-user

해결법: 
https://git-scm.com/book/ko/v1/%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0-Git-%EC%B5%9C%EC%B4%88-%EC%84%A4%EC%A0%95

참고하셔서 개발자 머신에 

```bash
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
```

깃헙에 사용하는 이메일 주소와 일치시켜 주셔야 커밋을 누가 했는지 정확히 처리되므로 
반드시 설정 하시기 바라며, 이름은 깃헙 아이디로 하시고 이메일은 반드시 일치해야 합니다.

개발자 머신 별로 초기에 1회만 하시면 됩니다.
참고하세요.