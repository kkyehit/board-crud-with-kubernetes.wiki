### Servlet이란?
- 클라이언트가 어떠한 요청을 하면 그에 대한 결과를 다시 전송해주어야 하는데, 이러한 역할을 하는 자바 프로그램이다.
- `MVC 패턴`에서 `Controller`로 이용된다.

### Servlet Container란?
- `Servlet`을 만들면 이를 관리해주는 것이 필요한데, 그러한 역할을 하는 것이 바로 `Servlet Container`이다.
- 일반적으로 통신을 하기 위해서는 `Socket`을 만들고 listen(), accept() 등을 수행해야하지만 `Servlet Container`는 이러한 기능을 `API`로 제공하여 복잡한 과정 없이 `Servlet`과 `Web Server`가 손쉽게 통신할 수 있게 해준다.
- `Servlet Class`를 로딩하여 `Instance`로 만들고, 초기화 메소드 호출 및 요청에 대한 적절한 `Servlet` 메소드를 호출한다. 또한, `Servlet`이 생명을 다 한 순간에는 적절하게 `Garbage Collection`을 진행한다.
- `Servlet Container`는 요청이 올 때 마다 새로운 자바 `thread`를 하나 생성하는데, `HTTP` service 메소드를 실행하고 나면, `thread`는 종료된다.
- 일반적으로 보안 관리는 `XML 배포 서술자` 에 기록하므로, 보안에 대해 수정할 일이 생겨도 자바 소스 코드를 수정하여 다시 컴파일 하지 않아도 보안 관리가 가능하다. 따라서 `Servlet Container`를 사용하면 개발자는 보안에 관련된 내용을 `Servlet` 또는 자바 `Class`에 구현하지 않아도 된다.
-  `Tomcat`은 `Servlet Container`이다

### JSP
- `JSP`는 `HTML` 코드 속에 `Java` 소스코드가 들어가는 구조를 갖는 Web Application Programming 기술
- `HTML`속에서 자바코드는 `<% 소스코드 %>` 또는 `<%= 소스코드 =%>`형태로 사용된다.
- 자바 소스코드로 작성된 부분은 웹 브라우저로 보내는 것이 아니라 웹 서버에서 실행되는 부분이다.
- `Servlet` 규칙은 복집하기 때문에 `JSP`가 나오게 되었는데 `JSP`는 `WAS(Web Application Server)`에 의하여 `Servlet Class`로 변환하여 사용되어 진다.
  - 만약 `Servlet`만 사용하여 사용자가 요청한 웹 페이지를 보여주려면 `println()`를 사용하여 HTML 문서를 작성해야 하는데 이는 추가/수정을 어렵게 하고, 가독성도 떨어지기 때문에 `JSP`를 사용하여 `Business Logic`과 `Presentation Logic`을 분리한다.
- 스크립트로 작성된 `JSP`는 `Servlet` 파일로 변환되고(`.Java`)  `.class`로 `Compile`된다. 그리고 `Servlet Container`에 적재되어 서비스 된다.

### 서블릿 표준 규약
- `WEB-INF > classes 폴더`에 Class 파일이 위치하도록 정의
- `Web.xml`에 `Servlet Class`를 등록한다. 
  - `Servlet 3.0` 부터는 `@WebServlet`을 사용하면 `Web.xml`에 등록하지 않아도 된다. `@WebServlet`의 `urlPattern` 속성에 매핑할 `url`을 지정한다.

### Dispatcher Servlet
- `Servlet Container`에서 HTTP 프로토콜을 통해 들어오는 모든 요청을 중앙 집중식으로 처리해주는 `Front Controller`
- `Tomcat`과 같은 `Servlet Container`가 요청을 받는데 이때 앞에서 서버로 들어오는 모든 요청을 처리하는 `Front Controller`를 `Spring`에서 정의하고 이를 `Dispatcher Servlet`이라고 한다.
- 공통적인 처리 작업을 `Dispatcher Servlet`에서 수행하고 적절할 세부 Controller로 작업을 전달한다.
- 기존에는 모든 `Servlet`에 대한 `URL 매핑`을 위해 `web.xml`에 모두 등록해주어야 했지만, `dispatcher-servlet`이 모든 요청을 handling 하게 되어 작업이 편리해졌다.

#### 동작 원리
  1. Client가 URL을 이용해 요청을 한다.
  2. DispatcherServlet에서 URL에 매핑할 Controller가 있는지 검색한다.
  3. 해당 Controller에게 처리를 요청한다.
  4. Controller는 Client의 요청을 처리하고 결과를 출력할 View의 이름을 DispatcherServlet에게 전달한 후 DispatcherServlet가 ViewResolver에게 전달한다.
  5. ViewResolver는 View 이름를 토대로 View를 검색한다.
  6. ViewResolver에서 처리 경과를 View에게 송신한다.
  7. 처리 결과가 포함된 View를 DispatcherServlet에게 전달한다.
  8. DispatcherServlet은 최종결과를 Client에게 보낸다.
 
### Spring 공식 문서 [link](https://docs.spring.io/spring-boot/docs/current/reference/html/spring-boot-features.html#boot-features-developing-web-applications)

#### 7.1.9. Template Engines
- Spring MVC는 동적 HTML을 제공할 수 있다.
- Spring MVC는 Thymeleaf, FreeMarker, JPS등 다양한 Templating 기술을 지원한다.
- Spring boot는 FreeMarker, Groovy, Thymeleaf, Musache에 대해 자동 구성을 지원한다.
- JSP는 내장된 Servlet Container과 사용할 때 한계가 있으므로 가능하면 피한다.


#### 7.4.5. JSP Limitation
- 내장된 Servlet Container로 Spring Boot Application을 구동할 때 JSP 지원에 한계가 있다.
- war packaging을 사용하면 Jetty와 Tomcat에서 작동한다. JSP는 jar 확장자를 사용할 때 지원되지 않는다.
- error.jsp를 만들어도 error를 handling 하는 default page를 override 하지 않는다. 대신 Custom error pages를 사용해야 한다.

### Directory 구조

      src
      └─ main
         └─ resource
            └─ templates (View: Thymeleaf, Groovy, Velocity 등)
            └─ static    (정적 컨텐츠 : html, css, js, image 등)

> tmplates에 jsp를 추가하여도 작동하지 않는다.


      src
      └─ main
         └─ webapp
            └─ WEB-INF
               └─ views (또는 jsp)

> views (또는 jsp)에 jsp 파일을 위치시킨다. ( WEB-INF폴더는 보안상 jsp 위치를 URL로 직접 접근할 수 없도록 한다.)

### application.yml

```yaml
spring:
  mvc:
    view:
      prefix: "/WEB-INF/view/"
      suffix: ".jsp"
```

>  jsp 페이지를 처리하기 위한 prefix와 suffix를 application.properties에 추가한다.


### dependency
- Spring boot는 웹 개발을 위해 자주 사용되는 Spring의 Component들과 Tomcat, Jetty등의 Web Application Server를 통합하였다.
- spring-boot-starter-web dependency는 tomcat이 포함되어 있지만 JSP 엔진을 포함하고 있지 않다.

  ```xml
  <dependency>
      <groupId>javax.servlet</groupId>
      <artifactId>jstl</artifactId>
  </dependency>

  <dependency>
      <groupId>org.apache.tomcat.embed</groupId>
      <artifactId>tomcat-embed-jasper</artifactId>
  </dependency>
  ``` 

  > **jstl** (Javaserver Page Standard Tag Library)
  > - HTML 코드 내에 Scriptlet 코드인 **<%= student %>** 를 **${student}** 로, **<%=if %>** 문을 **<c:if>** , **<%=for%>** 문을 **<c:forEach>** 로 대체하여 사용한다.
  > - JSTL은 라이브러리이기 때문에 core를 header에 추가해주어야 한다.  
  >  ```xml
  >     <% @taglib uri="http://java.sun.com/jstl/core" prefix="c" %>
  >  ```
  >  - JSP 파일에서 JSTL을 사용하지 않는다면 dependency를 추가하지 않아도 동작한다.

  > **tomcat-embed-jasper**
  > - Jasper는 Tomcat의 JSP 엔진이다.
  > - JSP를 Servlet으로 변환시켜 주는 역할을 한다.
  >   - 호출된 JSP파일을 Jasper가 컴파일 후 다시 HTML에 그려주는 역할
  > - `spring-boot-starter-web` 은 `tomcat-embed-jasper` 을 포함하고 있지 않아서 dependency에 따로 추가해야 한다.


### Controller
```java
@Controller
@Slf4j
public class WebController {
    @RequestMapping(value = "/web", method = RequestMethod.GET)
    public ModelAndView index(){
        /*model and view*/
        ModelAndView model = new ModelAndView("index");
        return model;
    }
}
```

### Scriptlet vs jstl

- Scriptlet  
  - Scriptlet은 JSP에서 Java 코드를 실행할 때 사용하는 code block이다.
```xml
<html>
 <body>
  <%
   for (int i = 1; i <= 10; i ++) {
  %>
  <%= i %><br/>
  <%
  }
  %>
  <%= request.getAttribute("person").getAddress().getCity() %>
 </body>
</html>
```

- jstl  

```xml
<% @taglib uri="http://java.sun.com/jstl/core" prefix="c" %>
<html>
  <body>
   <c:forEach var="i" begin="1" end="10" step="1">
    <c:out value="${i}"/>
    <br/>
   </c:forEach>

    ${person.address.city}
  </body>
</html>
```

### return index.jsp
```java
    @RequestMapping(value = "/web", method = RequestMethod.GET)
    public String index(){
        return "index";
    }
```

```java
    @RequestMapping(value = "/web", method = RequestMethod.GET)
    public ModelAndView index(){
        ModelAndView model = new ModelAndView("index");
        return model;
    }
```
     
***  
##### ref.
[서블릿(Servlet이란?)](https://mangkyu.tistory.com/14)  
[JSP 작동 원리](http://www.libqa.com/wiki/155)  
[war 파일](https://velog.io/@ljina0218/war-%ED%8C%8C%EC%9D%BC) 
[Servlet 기초](https://dlsdn73.tistory.com/590)   
[Dispatcher-Servlet이란](https://mangkyu.tistory.com/18)  
[갓대희의 작은공간](https://goddaehee.tistory.com/204)  
[jstl](https://daesuni.github.io/jstl/)  
[jasper](https://thisisnew-storage.tistory.com/6)  
[spring과 spring boot의 차이](https://annajinee.tistory.com/20)  
[[Spring/링크] Spring(MVC) 와 Spring Boot의 차이](https://it-and-life.tistory.com/276)  
[Spring Boot vs. Spring MVC vs. Spring 의 비교](http://blog.naver.com/PostView.nhn?blogId=sthwin&logNo=221271008423&parentCategoryNo=&categoryNo=50&viewDate=&isShowPopularPosts=true&from=search)  

