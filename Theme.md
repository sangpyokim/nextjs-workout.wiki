## 설명
styled-components에서 제공하는 ThemeProvider로는 _Document 수정시 SSR에서 미리 CSS를 로드할 수 있었지만 다크모드, 화이트모드를 구분해서 값을 가져오는 것은 불가해보였다.<br/>
할 수는 있지만 FOUC가 발생해 깜빡거리는게 매우 싫었다.<br/>
해결하기위해서 css 변수를 사용했다.<br/>
마찬가지로 페이지 로드시 _Document에서 테마모드 값을 먼저 가져오고 화면을 그린다.<br/>
현재 다크모드 개발완료이며, 화이트모드 작업중이다. 다른 테마도 생각 중이다.<br/>

## Dark Theme
{<br/>
&nbsp; &nbsp;  headerBackground: '#2d333b', <br/>
&nbsp; &nbsp;  headerTextColor: 'rgba(205,217,229,0.7)',<br/>
&nbsp; &nbsp;  background: '#22272e',<br/>
&nbsp; &nbsp;  borderColor: 'rgba(205,217,229,0.1)',<br/>
&nbsp; &nbsp;  textColor: '#adbac7',<br/>
&nbsp; &nbsp;  textSubColor: '#768390cd',<br/>
&nbsp; &nbsp;  buttonBackgroundColor: '#373e47',<br/>
&nbsp; &nbsp;  toggleOn: '#316dca',<br/>
&nbsp; &nbsp;  toggleOff: '#293F65',<br/>
&nbsp; &nbsp;  toggleBackGroundOn: '#293F65',<br/>
&nbsp; &nbsp;  toggleBackGroundOff: '#1D2128',<br/>
&nbsp; &nbsp;  toggleBorderColor: '#565F6B',<br/>
&nbsp; &nbsp;  inputColor: '#768390',<br/>
&nbsp; &nbsp;  inputPlaceholderColor: '#636e7b',<br/>
&nbsp; &nbsp;  inputBackgroundColor: '#2d333b',<br/>
&nbsp; &nbsp;  buttonBGColorHover: '#444c56',<br/>
&nbsp; &nbsp;  buttonBorderColorHover: '#768390',<br/>
}<br/>

## Write Theme (개발중)

## another Theme (...)