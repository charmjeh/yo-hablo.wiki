
참고 자료

1) CSS-in-JS에서 CSS-in-CSS로 바꿔야 하는 이유
https://blueshw.github.io/2020/09/14/why-css-in-css/
2) CSS-in-JS(Styled Components) vs CSS-inCSS(CSS Modules) 성능 비교
https://blueshw.github.io/2020/09/27/css-in-js-vs-css-modules/

Q. 원래 styled.module.css 식으로 되어있는걸 styled component로 변경해야 할까??

1. 스타일에는 CSS-in-JS(Styled Components가 대표)와 CSS-in-CSS(CSS Modules가 대표)가 있다
 - 성능이 더 중요하다면 인터랙션 및 렌더링마다 컴포넌트를 그려주는 방식보다는 CSS-in-CSS 추천
 - 개발 생산성이 더 중요하고 동적인 웹페이지 위주로 만들거라면 CSS-in-JS 추천