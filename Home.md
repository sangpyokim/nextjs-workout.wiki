

## 홈 페이지 전체화면 요약


![](https://raw.githubusercontent.com/sangpyokim/nextjs-workout/main/pageImage/home/home.png)

 1. 빨간색: 현재 선택 된 아이템입니다.
 2. 주황색: 현재 더블타이머로 싱글타이머와 더블타이머가 있습니다. 타이머가 진행 시 선택 된 아이템의 시간도 누적됩니다.
 3. 초록색: 타이머의 설명과 타이머 설정을 할 수 있습니다.
 4. 청록색: 만들어진 아이템에 대해서 수정과 삭제를 할 수 있습니다.

<br />

## 1. 타이머

### ✔️ 1.1 싱글타이머
<details>
	<summary>1. 싱글 타이머 사진 📷</summary>
	<div markdown="1">

![](https://raw.githubusercontent.com/sangpyokim/nextjs-workout/main/pageImage/home/singleTimer.png)
   </div>
</details>

- 타이머가 한개인 것이며, 준비, 진행, 끝, 멈춤의 상태가 존재합니다.
- 준비 -> 진행, 진행 -> 멈춤, 멈춤 -> 끝의 상태 변화가 있을 때 데이터베이스에 현재 타이머의 상태변화가 기록됩니다.
- 타이머의 상태가 끝이 되었을 때 현재 선택된 아이템의 세트 수를 1증가 시킵니다.
- 진행 상태일 때 현재 타이머 값과 아이템의 값을 데이터베이스에 저장합니다.

### ✔️ 1.2 더블타이머

<details>
	<summary>2. 더블 타이머 사진 📷</summary>
	<div markdown="2">

![](https://raw.githubusercontent.com/sangpyokim/nextjs-workout/main/pageImage/home/doubleTimer.png)
   </div>
</details>


- 타이머가 두개인 것이며, 첫번째 타이머가 끝나면 바로 두번째 타이머가 시작됩니다. 싱글타이머와 마찬가지로 준비, 진행, 끝, 멈춤의 상태가 존재합니다.
- 기능은 싱글타이머와 동일합니다

### ✔️ 1.3 타이머 설정

<details>
	<summary>3. 타이머 설정 사진 📷</summary>
	<div markdown="3">

![](https://raw.githubusercontent.com/sangpyokim/nextjs-workout/main/pageImage/home/timerSetting.png)
   </div>
</details>

- 타이머의 설정이며 싱글 | 더블 모드, 시간 표시 형식 변경, 시간 설정이 가능합니다.
- 페이지 로드시 먼저 localStorage를 읽고 세팅값을 가져오며, 없다면 서버에 저장된 세팅값을 가져옵니다.
- 세팅 값 변경 시 localStorage와 서버에 값을 저장합니다.
- 시간 설정은 초단위로 설정하며 최대 5자리로 지정할 수 있습니다. ex) 600 == 10분, 100000 불가능

### ✔️ 1.4 타이머 설명

<details>
	<summary>  4.  타이머 설명 사진 📷 </summary>
	<div markdown="4">

![](https://raw.githubusercontent.com/sangpyokim/nextjs-workout/main/pageImage/home/des.png)
   </div>
</details>

- 타이머 사용법에 대한 설명입니다.

## 2. 아이템

### ✔️ 2.1 아이템
<details>
	<summary>2.1 아이템 사진 📷</summary>
	<div markdown="2.1">

![](https://raw.githubusercontent.com/sangpyokim/nextjs-workout/main/pageImage/home/item.png)
   </div>
</details>

- 아이템은 타이틀, 세트, 누적 시간이 존재
- 클릭시 현재 선택된 아이템으로 선정
- 현재 선택된 아이템은 한개

### ✔️ 2.2 아이템 생성
<details>
	<summary>2.2 아이템 생성 사진 📷</summary>
	<div markdown="2.2">

![](https://raw.githubusercontent.com/sangpyokim/nextjs-workout/main/pageImage/home/makeItem.png)
   </div>
</details>

- 추가 버튼 클릭시 아이템 생성
- 타이틀을 입력해야 아이템 생성
- esc키 입력으로 아이템 생성 취소
- enter키 입력, 아이템 외부 클릭시 아이템 생성
- 아이템 생성시 데이터베이스에 저장

### ✔️ 2.3 아이템 수정, 삭제
<details>
	<summary>3. 아이템 수정, 삭제 사진 📷</summary>
	<div markdown="2.3">

![](https://raw.githubusercontent.com/sangpyokim/nextjs-workout/main/pageImage/home/updateItem.png)
   </div>
</details>

- 수정: 아이템의 타이틀 변경 후 데이터베이스에 저장
- 삭제: 아이템 완전 삭제





