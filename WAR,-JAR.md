## **WAR**(WebApplication Archive)
- Web Application저장소라는 뜻으로 Web Application을 압축해 저장해 놓은 파일이다.
- WAS에서 구동 될 수 있는 구조를 담고 있다.
#### 배포
- Tomcat을 기준으로 세가지 배포 방법이 있다.  
  1. Web Application Project 그대로 복사하여 WAS webapps 폴더 하위에 복사하여 배포
  2. Project.war로 압축하여 webapps 폴더 하위에 복사한 후 Tomcat을 기동하여 자동 배포
  3. Tomcat 관리자 페이지에서 Project.war 파일을 등록하여 자동으로 배포
- 1번은 local에서 테스트를 할 경우에 적합하고 2,3번은 운영 서버로 .war파일만 옮겨 배포하는 경우에 적합하다.

## **JAR**(Java ARchive)
- 여러 개의 Java Class 파일과, Java Class 들이 이용하는 관련 Resource(텍스트, 그림 등) 및 metadata를 하나의 파일로 모아서 자바 플랫폼에 응용 소프트웨어나 라이브러리를 배포하기 위한 소프트웨어 패키지 파일 포맷 (자바 프로젝트 압축 파일)
- ZIP 파일 압축 알고리즘을 기반으로 만들어졌다.
- JAR 파일은 Java Runtime이 효율적으로 애플리케이션을 배치(Deploy)할 수 있는 수단으로 설계되었다.
- JAR 파일은 META-INF/MANIFEST.MF경로에 위치한 MANIFEST.MF 파일을 선택적으로 포함할 수 있다. 
- MANIFEST.MF 파일 안에는, 어떻게 JAR 파일을 이용하는지 기술한 엔트리 정보가 적혀있다. 
  - ex) classpath(Java) 엔트리를 사용하면 해당 JAR 파일과 함께 로드할 다른 JAR 파일들을 지정할 수 있다. 
- java.util.zip 패키지는 JAR 파일을 읽고 쓰는 Java Class들을 포함하고 있다.
- 톰캣에 앱을 올리려면 독립실행형 jar가 아니라 war 형식으로 빌드되어야 한다.

## **jAR** vs **WAR**
|      | **JAR** | **WAR** |
|---|---|---|
|실행| **JRE** (Java Runtime Environment) 만으로 실행 가능|`Tomcat`, `Weblogic` 같은 **웹 서버** (WEB) 또는 **웹 컨테이너** (WAS) 필요|
|목적| Library나 일반 Application 배포 | Web Application 배포 목적|
|구조|[Jar 파일 구조](#jar-파일-구조)| [War 파일 구조](#war-파일-구조) |
||BOOT-INF에 webapp 하위 파일이 포함되지 않는다.|WEB-INF에 webapp 하위 파일이 포함된다.| 

#### Jar 파일 구조

```
└─board-0.0.1-SNAPSHOT
    ├─BOOT-INF
    │  │  classpath.idx         (POM.xml의 dependency에 작성한 Library목록이 작성되어 있다.)
    │  │  
    │  ├─classes
    │  │  │  application.yml	( resource 하위 파일들이 포함된다. )
    │  │  │  banner.txt
    │  │  │  data.sql
    │  │  │  
    │  │  └─com		        (java 하위 파일이 포함되며 작성한 Code가 .class 형태로 포함된다.)
    │  │      └─project
    │  │          └─board
    │  │              ├─config
    │  │              ├─controller
    │  │              ├─model
    │  │              ├─repository
    │  │              └─service
    │  └─lib			(POM.xml의 dependency에 작성한 Library가 포함된다.)
    ├─META-INF
    │  │  MANIFEST.MF
    │  │  
    │  └─maven
    │      └─com.project.board
    │          └─board
    │                  pom.properties	 ( project에 대한 groupId, artifactId, version 정보가 포함된다. )
    │                  pom.xml		 ( 작성한 pom.xml 내용이다. )
    │                  
    └─org
        └─springframework 
            └─boot			 (Spring Boot와 관련된 class들과 jar파일이 포함된다.)
                └─loader
```

#### War 파일 구조

```
└─board-0.0.1-SNAPSHOT
    ├─META-INF
    │  │  MANIFEST.MF
    │  │  
    │  └─maven
    │      └─com.project.board
    │          └─board
    │                  pom.properties	 ( project에 대한 groupId, artifactId, version 정보가 포함된다. )
    │                  pom.xml		 ( 작성한 pom.xml 내용이다. )
    │                  
    ├─org
    │  └─springframework
    │      └─boot		 (Spring Boot와 관련된 class들과 jar파일이 포함된다.)
    │          └─loader
    │                      
    └─WEB-INF
        ├─classes
        │  │  application.yml		( resource 하위 파일들이 포함된다. )
        │  │  banner.txt
        │  │  data.sql
        │  │  
        │  └─com		        (java 하위 파일이 포함되며 작성한 Code가 .class 형태로 포함된다.)
        │      └─project
        │          └─board
        │              ├─config
        │              ├─controller
        │              ├─model
        │              ├─repository
        │              └─service
        │                      
        ├─lib			(POM.xml의 dependency에 작성한 Library가 포함된다.)
        └─view			(/webapp/WEB-INF/view에 포함된 파일이다.)
                index.jsp
                

```

### Jar로 실행하면서 JSP 쓰는 방법
- `./src/main/webapp/WEB-INF/view/`에 `*.jsp`를 추가한다.

### MANIFEST.MF
- `Menifest 파일`의 내용을 `이름-값` 쌍이다.
- `JVM`에게 `Application`의 진입점을 알려준다. 
    - 진입 점은 `public static void main(String []args)`가 있는 Class이다.
    - `Main-Class: classname`
    -  `Spring Boot 프로젝트`의 경우 `MANIFEST파일`을 확인하면 `org.springframework.boot.loader.JarLauncher`라는 클래스로 설정되어 있다.
-  다른 jar 파일을 참조할 수 있다.
    - `Class-Path: servlet.jar infobus.jar`
- 패키지 버전 관리
    - `Implementation-Title: board`
    - `Implementation-Version: 0.0.1-SNAPSHOT`

***
##### ref.
[war](https://dololak.tistory.com/31)  
[war 배포](https://zetawiki.com/wiki/%EC%8A%A4%ED%94%84%EB%A7%81%EB%B6%80%ED%8A%B8_war_%ED%8C%8C%EC%9D%BC%EB%A1%9C_%ED%86%B0%EC%BA%A3%EC%97%90_%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0)  
[jar](https://ko.wikipedia.org/wiki/JAR_(%ED%8C%8C%EC%9D%BC_%ED%8F%AC%EB%A7%B7))  
[jar vs war](https://ifuwanna.tistory.com/224)
[jar, war 차이 정리](http://itnovice1.blogspot.com/2019/01/jar-war.html)  
[java에서 MANIDEST.MF 사용](https://c10106.tistory.com/6572?category=679528)  
[SpringBoot 구동 원리](https://seongmun-hong.github.io/springboot/Spring-boot-Spring-Boot-Principal)
