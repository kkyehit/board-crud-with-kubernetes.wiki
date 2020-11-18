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
		/WEB-INF/spring/application-context.xml
		/WEB-INF/spring/application-context-security.xml
	</param-value>
</context-param>
```
> contextConfigLocation 초기화 파라미터에 설정 파일 목록을 지정한다.
> ContextLoaderListener는 서버가 기동되면 context config를 읽어 빈 구성 등의 초기 작업을 수행하는 역할을 한다








[Spring Web MVC 프로젝트 생성 및 세팅 - XML 설정 사용](https://atoz-develop.tistory.com/entry/IntelliJ-Spring-Web-MVC-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%83%9D%EC%84%B1-%EB%B0%8F-%EC%84%B8%ED%8C%85-XML-%EC%84%A4%EC%A0%95-%EC%82%AC%EC%9A%A9)
[spring기반 web.xml 설정](https://seongilman.tistory.com/16)  
[초기설정 - 설정 파일 정리, web.xml](https://yeahajeong.tistory.com/48)  
[web.xml의 이해](http://wiki.gurubee.net/pages/viewpage.action?pageId=26740333)  
[[web] web.xml 설정 내용, 역할](https://gmlwjd9405.github.io/2018/10/29/web-application-structure.html)  
[서블릿 프로그래밍(1)](https://velog.io/@lej7122/Chapter03-%EC%84%9C%EB%B8%94%EB%A6%BF-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D1)  
[개발 환경 구축하기 첫 번째 web.xml](https://jayviii.tistory.com/)