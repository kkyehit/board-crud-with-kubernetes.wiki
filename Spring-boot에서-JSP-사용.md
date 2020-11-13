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

    spring:
      mvc:
        view:
          prefix: "/WEB-INF/view/"
          suffix: ".jsp"

>  jsp 페이지를 처리하기 위한 prefix와 suffix를 application.properties에 추가한다.


### dependency
      <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>jstl</artifactId>
      </dependency>

      <dependency>
            <groupId>org.apache.tomcat.embed</groupId>
            <artifactId>tomcat-embed-jasper</artifactId>
      </dependency>


##### ref.
[갓대희의 작은공간](https://goddaehee.tistory.com/204)
