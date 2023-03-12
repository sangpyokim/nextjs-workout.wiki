
## 로그인 모달

### 1. 로그인 모달 전체화면 요약

![](https://raw.githubusercontent.com/sangpyokim/nextjs-workout/main/pageImage/signIn/index.png)

 1. 구글로그인을 진행합니다.
 2. 아이디, 비밀번호로 로그인합니다.
 3. 회원가입 모달로 이동합니다.

### 2. 로그인 모달 시도

![](https://raw.githubusercontent.com/sangpyokim/nextjs-workout/main/pageImage/signIn/try/fail.png)![](https://raw.githubusercontent.com/sangpyokim/nextjs-workout/main/pageImage/signIn/try/id.png)![](https://raw.githubusercontent.com/sangpyokim/nextjs-workout/main/pageImage/signIn/try/password.png)

1. id는 이메일로 되어있어야합니다.
2. password는 단순 6자이상 18자이하
3. 일치하는 이메일이없다면 에러를 표시합니다.


### 3. 회원가입 모달

![](https://raw.githubusercontent.com/sangpyokim/nextjs-workout/main/pageImage/signIn/signUp.png)

1. 이름은 숫자와 영문으로만 이루어져있습니다. 추후에 닉네임으로 사용됩니다.
2. id는 이메일로 되어있어야합니다.
3. password는 단순 6자이상 18자이하입니다.
4. 이미 존재하는 아이디라면 에러를 표시합니다.