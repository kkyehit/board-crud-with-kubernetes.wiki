## Template Engine  
- Template 양식과 자료를 결합하여 문서를 만들어 내는 소프트웨어

|||Server Side Template Engine||Client Side Template Engine|
|--||--||--|
|||HTML에서 그대로 사용되는 부분은 Template로 만들어 두고 서버에서 가져온 데이터를 이용해 동적으로 HTML을 생성한다.||데이터를 받은 후 DOM 객체에 동적으로 그려준다. Web Page에서 탭을 누르면 같은 형식의 프레임에 내용만 바뀌게 하는 것이 Client Side Template Engine이다.|
|||EX) javascript Template Engine(EJS, Jade, Handlebars.js)  EX) java Template Engine(Freemarker, Thymeleaf, Groovy, JSP)||Ex) Mustache, Squirrelly, Handlers.js |
|||||HTML Dom이 다 그려진 상태에서 서버 통신 없이 화면을 변경하기 위해 필요하다.|
 
#### Web Template Engine  
  - View Code(html)과 Data Logic Code을 분리해 주는 기능을 하며 이를 결합하여 Result Page를 만든다.
  
[[Template Engine] 템플릿 엔진(Template Engine)이란](https://gmlwjd9405.github.io/2018/12/21/template-engine.html)  
[웹 템플릿 엔진이란](https://nesoy.github.io/articles/2017-03/web-template)  
[nodejs의 template engine](https://m.blog.naver.com/on21life/221640988090)
[템플릿 엔진이란?](https://insight-bgh.tistory.com/252)