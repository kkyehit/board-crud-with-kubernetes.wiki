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

> Tomcat에서 실행이 되고 .jsp 페이지 까지 접근된다.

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


***
#### ref.
[Tomcat 명령어_개발자 밍구](https://mingggu.tistory.com/89)  
[Tomcat에 .war 파일 배포](https://its-easy.tistory.com/4)  
[Spring Boot Project Tomcat에 배포](https://steady-hello.tistory.com/53)  
[왜 SpringBootServletInitializer를 사용해야 할까](https://medium.com/@SlackBeck/spring-boot-%EC%9B%B9-%EC%95%A0%ED%94%8C%EB%A6%AC%EC%BC%80%EC%9D%B4%EC%85%98%EC%9D%84-war%EB%A1%9C-%EB%B0%B0%ED%8F%AC%ED%95%A0-%EB%95%8C-%EC%99%9C-springbootservletinitializer%EB%A5%BC-%EC%83%81%EC%86%8D%ED%95%B4%EC%95%BC-%ED%95%98%EB%8A%94%EA%B1%B8%EA%B9%8C-a07b6fdfbbde)  
[servlet과 servlet container 정의](https://diaryofgreen.tistory.com/31)