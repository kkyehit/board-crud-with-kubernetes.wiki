
## Template Engine  
- Template 양식과 자료를 결합하여 문서를 만들어 내는 소프트웨어
- 대부분의 Template Engine은 HTML에 비해 간단한 문법을 사용함으로서 코드량을 줄일 수 있고 재사용성을 높일 수 있다.

| | Server Side Template Engine|Client Side Template Engine|
|--|----|--|
| |HTML에서 그대로 사용되는 부분은 Template로 만들어 두고 서버에서 가져온 데이터를 이용해 동적으로 HTML을 생성한다.|데이터를 받은 후 DOM 객체에 동적으로 그려준다. Web Page에서 탭을 누르면 같은 형식의 프레임에 내용만 바뀌게 하는 것이 Client Side Template Engine이다.|
| |EX) javascript Template Engine(EJS, Jade, Handlebars.js)<br>EX) java Template Engine(Freemarker, Thymeleaf, Groovy, JSP)   |Ex) Mustache, Squirrelly, Handlers.js |
| | |HTML Dom이 다 그려진 상태에서 서버 통신 없이 화면을 변경하기 위해 필요하다. 이때, Client Side Template Engine을 사용하지 않고 javascript로만 html을 Rendering하고자 하면 코드가 늘어나 DOM의 형태를 파악하기 어려워 질 수 있다.|

| |layout template engine|text template engine|
|--|----|--|
| |중복되는 code를 사용하지 않고 지정된 페이지 레이아웃에 페이지 타일을 조합하여 완전한 페이지로 만들어 준다. | Template 양식에 적절한 데이터를 넣어 결과 문서를 출력한다. |
||Apache Tiles, Sitemesh등 |Freemarker, Thymeleaf, JSP 등|

||Spring MVC Template Engine|Spring Boot Template Engine|
|--|----|--|
||JSP, Thymeleaf, Groovy, Freemarker, Jade4j ...| Thymeleaf, Groovy, Freemarker|
|||JSP는 Embedded Servlet Container를 사용하는 SpringBoot에서 제한 사항이 있다.|

#### Web Template Engine  
  - View Code(html)과 Data Logic Code을 분리해 주는 기능을 하며 이를 결합하여 Result Page를 만든다.

#### Natural Template
  - 최종 결과 만큼 유효한 문서가 될 수 있는 template, engine의 문법은 문서의 구조를 깨뜨리지 않는다.
  - thymeleaf는 Natural Template engine이다.

  
[[Template Engine] 템플릿 엔진(Template Engine)이란](https://gmlwjd9405.github.io/2018/12/21/template-engine.html)  
[웹 템플릿 엔진이란](https://nesoy.github.io/articles/2017-03/web-template)  
[nodejs의 template engine](https://m.blog.naver.com/on21life/221640988090)
[템플릿 엔진이란?](https://insight-bgh.tistory.com/252)
[Spring I/O 2012: Natural Templating in Spring MVC with Thymeleaf](https://www.slideshare.net/thymeleaf/spring-io-2012-natural-templating-in-spring-mvc-with-thymeleaf)
