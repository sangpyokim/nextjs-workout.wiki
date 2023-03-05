

## 홈 페이지 전체화면 요약


![](https://raw.githubusercontent.com/sangpyokim/nextjs-workout/main/pageImage/home/home.png)

 1. 빨간색: 현재 선택 된 아이템입니다.
 2. 주황색: 현재 더블타이머로 싱글타이머와 더블타이머가 있습니다. 타이머가 진행 시 선택 된 아이템의 시간도 누적됩니다.
 3. 초록색: 타이머의 설명과 타이머 설정을 할 수 있습니다.
 4. 청록색: 만들어진 아이템에 대해서 수정과 삭제를 할 수 있습니다.

<br />

## 1. 타이머

### ✔️ 1.1 싱글타이머: 타이머가 한개인 것이며, 준비, 진행, 끝, 멈춤의 상태가 존재합니다.
<details>
	<summary>1. 싱글 타이머 사진 📷</summary>
	<div markdown="1">

![](https://raw.githubusercontent.com/sangpyokim/nextjs-workout/main/pageImage/home/singleTimer.png)
   </div>
</details>

- 준비 -> 진행, 진행 -> 멈춤, 멈춤 -> 끝의 상태 변화가 있을 때 데이터베이스에 현재 타이머의 상태변화가 기록됩니다.
- 타이머의 상태가 끝이 되었을 때 현재 선택된 아이템의 세트 수를 1증가 시킵니다.
- 진행 상태일 때 현재 타이머 값과 아이템의 값을 데이터베이스에 저장합니다.

### ✔️ 1.2 더블타이머: 타이머가 두개인 것이며, 첫번째 타이머가 끝나면 바로 두번째 타이머가 시작됩니다. 싱글타이머와 마찬가지로 준비, 진행, 끝, 멈춤의 상태가 존재합니다.

<details>
	<summary>2. 더블 타이머 사진 📷</summary>
	<div markdown="2">

![](https://raw.githubusercontent.com/sangpyokim/nextjs-workout/main/pageImage/home/doubleTimer.png)
   </div>
</details>



기능은 싱글타이머와 동일합니다

### ✔️ 1.3 타이머 설정: 타이머의 설정이며 싱글 | 더블 모드, 시간 표시 형식 변경, 시간 설정이 가능합니다.

<details>
	<summary>3. 타이머 설정 사진 📷</summary>
	<div markdown="3">

![](https://raw.githubusercontent.com/sangpyokim/nextjs-workout/main/pageImage/home/timerSetting.png)
   </div>
</details>


- 페이지 로드시 먼저 localStorage를 읽고 세팅값을 가져오며, 없다면 서버에 저장된 세팅값을 가져옵니다.
- 세팅 값 변경 시 localStorage와 서버에 값을 저장합니다.
- 시간 설정은 초단위로 설정하며 최대 5자리로 지정할 수 있습니다. ex) 600 == 10분, 100000 불가능

### ✔️ 1.4 타이머 설명: 타이머 사용법에 대한 설명입니다.

<details>
	<summary>  4.  타이머 설명 사진 📷 </summary>
	<div markdown="4">

![](https://raw.githubusercontent.com/sangpyokim/nextjs-workout/main/pageImage/home/des.png)
   </div>
</details>




