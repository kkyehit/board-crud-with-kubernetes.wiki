## Tomcat
- `Servlet Container`(또는` Web Container`)만 있는 `Web Application Server`이다.
- `Tomcat`은 웹 서버와 연동하여 실행할 수 있는 자바 환경을 제공하여 `자바서버 페이지(JSP)`와 `자바 서블릿`이 실행할 수 있는 환경을 제공하고 있다. 
- `Tomcat`은 관리툴을 통해 설정을 변경할 수 있지만, `XML 파일`을 편집하여 설정할 수도 있다. 
- `Tomcat`은 HTTP 서버도 자체 내장하기도 한다.
#### `Apache Tomcat`
- `Tomcat`이 `Apache`의 기능 일부를 가져와서 제공해주는 형태이기 때문에 같이 합쳐서 부른다
- `Apache`: `Web server`로 정적인 페이지만 처리하는 역할을 한다.

## Tomcat의 동작 원리
  1. `Http Request`를 `Servlet Container`에 전송한다.
  1. `Servlet Container`는 `HttpServletRequest`, `HttpServletResponse` 두 객체를 생성한다.
  1. 사용자가 요청한 `URL`을 분석해 어느 `Servlet` 에 대한 요청인지 탐색한다.
  1. 만약 해당 `Servlet`이 한 번도 실행된 적 없거나, 현재 메모리에 생성된 `instance`가 없다면 새로 `Servlet instance`를 생성하고 init()를 실행하여 초기화한 뒤 `thread`를 하나 생성한다.  
    - 이미`Servlet instance`가 존재할 경우에는 `thread`만 하나 생성한다.  
    - 각 `Servlet instance`는 `Servlet container` 당 하나만 존재하기 때문이다.
  1. `Container`는 **Servlet service()** 를 호출하며, `POST`, `GET` 여부에 따라 **doGet()** 또는 **doPost()** 를 호출한다.
  1. 실행된 `Method`는 동적인 페이지를 생성한 후 `HttpServletResponse` 객체에 응답을 보낸다.
  1. 응답이 완료되면 `HttpServletRequest`, `HttpServletResponse` 두 객체는 소멸된다.


## Tomcat 구동하기
### main code 수정

```java
/*수정 전*/
@SpringBootApplication
public class BoardApplication {
	public static void main(String[] args) {
		SpringApplication.run(BoardApplication.class, args);
	}
}
```

> Tomcat에서 실행이 되지 않는다.

```java
/*수정 후*/
@SpringBootApplication
public class BoardApplication extends SpringBootServletInitializer {
	@Override
	protected SpringApplicationBuilder configure(SpringApplicationBuilder builder) {
		return builder.sources(BoardApplication.class);
	}

	public static void main(String[] args) {
		//SpringApplication.run(BoardApplication.class, args);
		SpringApplication app = new SpringApplication(BoardApplication.class);
		app.run(args);
	}

}
```

> `Tomcat`에서 실행이 되고 `.jsp` 페이지 까지 접근 된다.  
> `Spring`을 `Apache Tomcat` 같은 `Servlet Container` 에서 동작하기 위해서는 `Web.xml`에 `Spring WebApplicationContext`를 구성 하는 작업이 필요하다.  
>   - `web.xml`은 서블릿 배포 기술자이다. 
>   - Tomcat과 같은 WAS가 최초로 구동될 때 `WEB-INF`디렉토리에 존재하는 `web.xml`을 읽고 Application설정을 구성한다. 
>   - 대표적으로 `서블릿 애플리케이션 컨텍스트(DispatcherServlet)`를 `web.xml`에 등록 하는 것이 있다.   
>
> `WebApplicationInitializer 인터페이스`는 `Spring Framework`에서 제공하는 `web.xml`에 작성하는 것을 대체하는 방법으로 `Servlet 3.0` 이상 환경에서 `web.xml`를 대신하여 `ServletContext`를 프로그래밍적으로 다룰 수 있다.  
> [쉬운구성](#[쉬운구성(Ease of configuration)](https://www.infoworld.com/article/2077995/java-concurrency-asynchronous-processing-support-in-servlet-3-0.html?page=2))

### Tomcat 명령어

1. 정지
    - `/apache-tomcat-7.0.82/bin/shutdown.sh` 실행
 
2. 구동
    - `/apache-tomcat-7.0.82/bin/startup.sh` 실행
    - either `JAVA_HOME`or `JRE_HOME` must been defined to run Tomcat

3. 로그 확인
    - `/apache-tomcat-7.0.82/logs` 경로로 이동 `tail -f catalina.out` 명령어 실행하여 로그 확인

4. 프로세스 구동 확인
    - `ps -ef | grep tomcat` 명령어를 실행하여 확인


### Tomcat에 .war 파일 배포
1. `/apache-tomcat-7.0.82/webapps` 폴더에 생성된 war파일 이동

2. Tomcat 기동
    - Linux 서버일 경우는 `/apache-tomcat-7.0.82/startup.sh`를 실행하고 Window 서버일 경우는 `/apache-tomcat-7.0.82/startup.bat`를 실행한다.

3. `http://localhost:8080/<WarName>` 으로 접속해서 테스트

### Tomcat 구동시 환경변수 설정
- `/apache-tomcat-9.0.39/bin/catalina.bat` 파일에 `set` 명령어 추가

```
set "AUTO_DDL=<>"
set "FILE_API_HOST=<HOST IP>"
set "FILE_API_PORT=<HOST PORT>"
set "MYSQL_PORT=<MySql port>"
set "MYSQL_PW=<MySql password>"
set "MYSQL_URL=<MySql url>"
set "MYSQL_USER=<MySql user>"
```

### Tomcat의 Context
- tomcat에서 작동하는 하나의 `web application`을 `context`라고 한다.  
#### 새로 추가한 Application을 'Root Context'로 설정하는 두 가지 방법
  - 첫 번째 :
    -  `maven`에서 `war파일`을 만들때 `pom.xml`에 설정으로 이름을 바꿀 수 있다.  
      ```xml
      <build>
        <finalName>ROOT</finalName>
      </build>
      ```
  - 두 번째 :
      - `tomcat server.xml`에 설정을 추가하면 디렉토리 이름과 상관없이 url에 루트로 접근이 가능하다.
      ```xml

      <Host name="localhost"  appBase="webapps" unpackWARs="true" autoDeploy="true">
        <Context path = "" docBase="board-0.0.1-SNAPSHOT" reloadable="false" />
        ...
      </Host>
      ```
### [쉬운구성(Ease of configuration)](https://www.infoworld.com/article/2077995/java-concurrency-asynchronous-processing-support-in-servlet-3-0.html?page=2)
With Servlet 3.0, you now have three options for configuring a Java Web application: annotations, the API, and XML. Annotations, introduced in Java 5, are widely accepted as a metadata facility at the Java source-code level. With annotations, the need for XML configuration is drastically lowered. The new specification introduces several handy annotations. The @WebServlet, @ServletFilter, and @WebServletContextListener annotations are equivalent to their corresponding tags in the web.xml deployment descriptor file.

Complementary techniques
A general rule that applies to various Java technologies is that configurations set programmatically take precedence over values in XML, and that XML always overrides annotations. I think of XML and annotations as complementary techniques. For relatively static settings closely related to specific Java classes, methods, properties, I would use source-level annotations. I prefer to use XML for more volatile, global settings not tied to Java source code to avoid recompilation on changes, or when I don't have access to the Java source code (because classes are wrapped in a JAR file), or when I need to override the settings defined in annotations.

At the same time, the specification augments the ServletContext class with a few methods -- ServletContext.addServletMapping(...) and ServletContext.addFilter(...), for example -- that allow you to alter configurations programmatically. The availability of annotations and these new methods as configuration options means a web.xml file is no longer required in a Java Web archive (WAR) file.


***
#### ref.
[Apache tomcat](https://ko.wikipedia.org/wiki/%EC%95%84%ED%8C%8C%EC%B9%98_%ED%86%B0%EC%BA%A3)  
[Apache Tomcat 차이](https://wodonggun.github.io/wodonggun.github.io/study/%EC%95%84%ED%8C%8C%EC%B9%98-%ED%86%B0%EC%BA%A3-%EC%B0%A8%EC%9D%B4.html)  
[Tomcat의 설정과 동작](https://kchanguk.tistory.com/4)  
[Tomcat 명령어_개발자 밍구](https://mingggu.tistory.com/89)  
[Tomcat에 .war 파일 배포](https://its-easy.tistory.com/4)  
[Spring Boot Project Tomcat에 배포](https://steady-hello.tistory.com/53)  
[왜 SpringBootServletInitializer를 사용해야 할까](https://medium.com/@SlackBeck/spring-boot-%EC%9B%B9-%EC%95%A0%ED%94%8C%EB%A6%AC%EC%BC%80%EC%9D%B4%EC%85%98%EC%9D%84-war%EB%A1%9C-%EB%B0%B0%ED%8F%AC%ED%95%A0-%EB%95%8C-%EC%99%9C-springbootservletinitializer%EB%A5%BC-%EC%83%81%EC%86%8D%ED%95%B4%EC%95%BC-%ED%95%98%EB%8A%94%EA%B1%B8%EA%B9%8C-a07b6fdfbbde)  
[servlet과 servlet container 정의](https://diaryofgreen.tistory.com/31)  
[prefix설정](https://stackoverflow.com/questions/12893491/tomcat-url-prefix)  
[서버 프로그래밍에 대한 이해 context.xml /server.xml / web.xml](https://sallykim5087.tistory.com/130)
[Apache Tomcat Context 설정](https://sambalim.tistory.com/76)  
[tomcat Context 설정](https://m.blog.naver.com/PostView.nhn?blogId=goddlaek&logNo=220937395931&proxyReferer=https:%2F%2Fwww.google.com%2F)  
[WEB.xml 분석](https://m.blog.naver.com/PostView.nhn?blogId=blogpyh&logNo=221128330192&proxyReferer=https:%2F%2Fwww.google.com%2F)  