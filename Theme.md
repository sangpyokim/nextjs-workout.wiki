## 설명
styled-components에서 제공하는 ThemeProvider로는 _Document 수정시 SSR에서 미리 CSS를 로드할 수 있었지만 다크모드, 화이트모드를 구분해서 설정하는 것은 불가해보였다.
할 수는 있지만 FOUC가 발생해 깜빡거리는게 매우 싫었다.
해결하기위해서 css 변수를 사용했다.
마찬가지로 페이지 로드시 _Document에서 테마모드 값을 먼저 가져오고 화면을 그린다.
현재 다크모드 개발완료이며, 화이트모드 작업중이다. 다른 테마도 생각 중이다.

## Dark Theme
{
  headerBackground: '#2d333b', <br/>
  headerTextColor: 'rgba(205,217,229,0.7)',<br/>
  background: '#22272e',<br/>
  borderColor: 'rgba(205,217,229,0.1)',<br/>
  textColor: '#adbac7',<br/>
  textSubColor: '#768390cd',<br/>
  buttonBackgroundColor: '#373e47',<br/>
  toggleOn: '#316dca',<br/>
  toggleOff: '#293F65',<br/>
  toggleBackGroundOn: '#293F65',<br/>
  toggleBackGroundOff: '#1D2128',<br/>
  toggleBorderColor: '#565F6B',<br/>
  inputColor: '#768390',<br/>
  inputPlaceholderColor: '#636e7b',<br/>
  inputBackgroundColor: '#2d333b',<br/>
  buttonBGColorHover: '#444c56',<br/>
  buttonBorderColorHover: '#768390',<br/>
}<br/>

## Write Theme (개발중)

## another Theme (...)