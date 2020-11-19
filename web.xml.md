## web.xml
- Web Application의 Deployment Descriptor(배포서술자 ,DD)로 WEB-INF폴더 아래에 존재한다.
  - 배포 서술자는 web.xml 이외에도 EJB를 위한 ejb-jar.xml 등이 존재한다. 
- SUN에서 정한 규칙에 맞게 작성해야 하며 모든 WAS에 대하여 작성 방법이 동일하다.  
- 브라우저가 Java Servlet에 접근하기 위해서는 WAS(ex. Tomcat)에 필요한 정보(ex, 배포할 Servlet이 무엇인지, 해당 Servlet이 어떤 URL에 매핑되는지)를 알려줘야 해당하는 Servlet을 호출할 수 있다. 이 정보들을 기술하는 것이 web.xml이다.

### web.xml의 구조
```xml
<?xml version="1.0" encoding="UTF-8"?>
```  
> XML 파일을 알리는 부분이다.  

```xml
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://java.sun.com/xml/ns/javaee"xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd" id="WebApp_ID" version="3.0">
```  
> <web-app>은 web.xml 파일의 root element이다. 모든 설정은 <web-app></web-app> 사이에 위치한다.
> 위 설정은 http://java.sun.com/xml/ns/j2ee/web_app_3_0.xsd 파일의 schema를 따른다는 뜻이다.

```xml
<display-name>webStudy</display-name>
```
> 파일의 title과 같은 개념

```xml
<description>webStudy sample project</description>
```
> 배포 서술자에 대한 상세 기록

```xml
<listener>
	<!-- Creates the Spring Container shared by all Servlets and Filters -->
	<listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
</listener>

<!-- DB설정 등 비즈니스 로직 설정을 관리할 xml 설정 경로 지정 -->
<context-param>
	<param-name>contextConfigLocation</param-name>
		<param-value>
		/WEB-INF/service-context.xml
		/WEB-INF/dao-context.xml
		/WEB-INF/applicationContext.xml
		/WEB-INF/security-context.xml
	</param-value>
</context-param>
```   
> contextConfigLocation 초기화 파라미터에 설정 파일 목록을 지정한다.
> ContextLoaderListener는 서블릿에서 제공하는 ServletContextListener를 확장하여 만든 것으로 웹 어플리케이션이 서블릿 컨테이너에 로딩될 때 실행된다. ContextLoaderListener는 웹 어플리케이션이 로딩될 때 WebApplicationContext를 만드는 역할을 한다. 이렇게 생성된 WebApplicationContext는 ContextConfigLocation에 설정한 bean 설정 파일을 사용해서 웹 어플리케이션에서 사용할 객체를 관리해주는 역할을 한다. 즉, ContextLoaderListener는 서버가 기동 되면 context config를 읽어 빈 구성 등의 초기 작업을 수행하는 역할을 한다.
> 각 Bean에 대한 설정 파일을 따로 생성한다.
>  - service-context.xml: Service 관련
>  - dao-context.xml: Dao 관련
>  - applicationContext.xml: DataSource 관련, properties 등록, SessionFactory, TransactionManager 등
>  - security-context.xml: Security 관련, BCryptPasswordEncoder 등  
>
> DispatcherServlet에 의해 생성된 Bean은 ContextLoaderListener에 의해 생성된 Bean을 참조할 수 있다.
> <listener> 는 Application Listener Bean을 가리키기 위한 부분이며 해당 Bean은 Web Application에 등록이 되어 있어야 한다.
> <context-param>은 servlet context의 parameter를 선언해 주는 부분으로 web.xml의 전역 변수 역할을 한다고 볼 수 있다. (<init-param>은 지역변수 역할)

```xml
<servlet>
  <servlet-name>dispatcher</servlet-name>
  <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
  <!-- contextLoader가 Value에 위치한 설정 파일을 읽어, 해당 파일을 dispatcher servlet으로 만든다. -->
  <init-param>
    <param-name>contextConfigLocation</param-name>
    <!-- 명시하지 않으면 기본적으로 /WEB-INF/에서 [servlet-name]-servlet.xml을 가져온다. -->
    <param-value>/WEB-INF/spring/dispatcher-servlet.xml</param-value>
  </init-param>
  <!-- servlet 최초 요청시 우선순위 지정옵션 -->
  <load-on-startup>1</load-on-startup>
</servlet>

<!-- *.do로 끝나는 요청을 dispatcher라는 이름을 가진 servlet에서 처리한다. -->
<servlet-mapping>
  <servlet-name>dispatcher</servlet-name>
  <url-pattern>*.do</url-pattern>
</servlet-mapping>
```  
> Dispatcher Servlet은 Spring Container를 생성한다. (Spring Container는 Controller의 life cycle을 관리한다.) 또한 클라이언트의 요청을 처음으로 받고 요청을 controller에게 보내는 역할을 한다. 
> <servlet>은 servlet을 선언할 때 사용하는 요소로 선언에 필요한 정보를 담고 있다. spring에서는 보통 DispatcherServlet을 선언할 때 자주 볼 수 있다.
> <init-param>부분은 생략할 수 있다.

##### dispatcher-servlet.xml
```XML
<!-- Annotation 활성화 -->
<mvc:annotation-driven />

<!-- Component Package 지정 -->
<!-- 설정된 Package를 스캔하며 Annotation을 확인하고 bean을 생성해 Container에 담아둔다. -->
<context:component-scan base-package="controller"/>
<context:component-scan base-package="service"/>
<context:component-scan base-package="dao"/>

<!-- 정적인 data의 위치를 매핑한다. -->
<!-- controller의 처리 없이 바로 접근할 수 있도록 한다. -->
<mvc:resources mapping="/static/**" location="/static/" />
<mvc:resources mapping="/resources/**" location="/resources/" />

<!-- view resolver 설정 -->
<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
  <property name="prefix" value="/WEB-INF/views/"/>
  <property name="suffix" value=".jsp"/>
</bean>
```

```xml
<!-- 한글 처리 코드 -->
<filter> 
  <filter-name>encodingFilter</filter-name> 
  <filter-class>org.springframework.web.filter.CharacterEncodingFilter</filter-class> 
  <init-param> 
    <param-name>encoding</param-name> 
    <param-value>UTF-8</param-value> 
  </init-param> 
</filter>

<!-- 위에 지정한 encodingFilter이름을 모든 패턴에 적용 -->
<filter-mapping>
  <filter-name>encodingFilter</filter-name>
  <url-pattern>/＊</url-pattern>
</filter-mapping>
```  
> 필터는 웹 애플리케이션 전반에 걸쳐 특정 URL이나 파일 요청 시 사전에 처리할 작업을 수행(필터링)한 후 해당 요청을 처리하는 자바 웹 애플리케이션 유형 중 하나이다.
> <filter-mapping>  에서는 해당 필터를 적용할 URL패턴이나 Servlet을 등록한다.

```xml
<!-- 세선설정 -->
<session-config>
  <session-timeout>30</session-timeout>
</session-config>
```

```xml
<!-- 서버로 요청이 들어왔을떄 표시할 welcome file를 정의한다. -->
<welcome-file-list>
  <welcome-file>index.html</welcome-file>
  <welcome-file>index.jsp</welcome-file>
<welcome-file-list>
```

```xml
<!-- error code 혹은 exception type을 error page로 매핑한다. -->
<error-page>
    <error-code>404</error-code>
    <location>/error_page/404.jsp</location>
</error-page>
<error-page>
    <exception-type>java.lang.NullPointerException</exception-type>
    <location>/error_page/404.jsp</location>
</error-page>
```





[Spring Web MVC 프로젝트 생성 및 세팅 - XML 설정 사용](https://atoz-develop.tistory.com/entry/IntelliJ-Spring-Web-MVC-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%83%9D%EC%84%B1-%EB%B0%8F-%EC%84%B8%ED%8C%85-XML-%EC%84%A4%EC%A0%95-%EC%82%AC%EC%9A%A9)  
[spring기반 web.xml 설정](https://seongilman.tistory.com/16)  
[초기설정 - 설정 파일 정리, web.xml](https://yeahajeong.tistory.com/48)  
[web.xml의 이해](http://wiki.gurubee.net/pages/viewpage.action?pageId=26740333)  
[[web] web.xml 설정 내용, 역할](https://gmlwjd9405.github.io/2018/10/29/web-application-structure.html)  
[서블릿 프로그래밍(1)](https://velog.io/@lej7122/Chapter03-%EC%84%9C%EB%B8%94%EB%A6%BF-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D1)  
[개발 환경 구축하기 첫 번째 web.xml](https://jayviii.tistory.com/7)