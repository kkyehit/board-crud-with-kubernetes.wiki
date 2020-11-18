### Spring
- `Spring Framework`를 이용하면 `의존성 주입 (Dependency Injection, DI)`이나 `제어의 역행 (Inversion of Control, IoC)`을 통해 느슨하게 결합된 (Loosely Coupled) Application을 개발할 수 있다. 
- `Spring Framework`에는 다양한 `Spring Module`이 있다.
  -`Spring JDBC`, `Spring MVC`, `Spring AOP`, `Spring ORM`, `Spring JMS`, `Spring Test` 등
- `Spring Module`은 새로운 기능보다는 `추상(Abstraction)`을 제공한다.
  - 이를 이용하면 반복되고 중복되는 코드를 줄일 수 있다.

#### Spring MVC
- `Dispatcher Servlet`, `ModelAndView`, `View Resolver` 과 같은 개념을 통해 `Web Application` 개발을 쉽게 할 수 있도록 한다.

### Spring Boot
- `Spring`을 기반으로 하는 Application은 많은 설정을 필요로 한다.
  - `Spring MVC` 를 사용할 때, 우리는 `Component Scan`, `Dispatcher Servlet`, `View Resolver`, `Web jar` 들을 설정해야 한다.
- `Spring Boot`는 이를 해결하기 위해 .jar가 Application에 추가될 때 일부를 자동으로 설정한다.

#### Spring Boot Starter Projects
- `Spring Boot Starter`는 필요한 관련 종속성(Dependency)을 편하게 추가할 수 있는 기술자(Descriptor)이다.
  - ex) `Spring Boot Starter Web`
    - `Spring MVC`를 이용해 `Web Application` 개발을 하기 위해서는 `spring-webmvc`를 비롯한 `jackson-databind`, `hibernate-vaildator`, `log4j` 등을 의존성 목록에 추가해야 한다.
    - `Spring Boot`에서는 `spring-boot-starter-web` 종속성을 기술함으로써 필요한 종속성과 호환되는 버전을 한번에 추가할 수 있다.
    - `Spring Boot Starter Web`에는 `spring-webmvc`가 포함된다.
      ```
      org.springframework.boot:spring-boot-starter-web:2.3.1.RELEASE
      ├─org.springframework.boot:spring-boot-starter:2.3.1.RELEASE
      │ ├─org.springframework.boot:spring-boot:2.3.1.RELEASE
      │ ├─org.springframework.boot:spring-boot-autoconfigure:2.3.1.RELEASE
      │ ├─org.springframework.boot:spring-boot-starter-logging:2.3.1.RELEASE
      │ ├─ch.qos.logback:logback-classic:1.2.3
      │ │ ├─org.apache.logging.log4j:log4j-to-slf4j:2.13.3
      │ │ ├─org.slf4j:jul-to-slf4j:1.7.30
      │ ├─jakarta.annotation:jakarta.annotation-api:1.3.5
      │ ├─org.springframework:spring-core:5.2.7.RELEASE
      │ ├─org.yaml:snakeyaml:1.26
      ├─org.springframework.boot:spring-boot-starter-json:2.3.1.RELEASE
      │ ├─org.springframework.boot:spring-boot-starter:2.3.1.RELEASE
      │ ├─org.springframework:spring-web:5.2.7.RELEASE
      │ ├─com.fasterxml.jackson.core:jackson-databind:2.11.0
      │ ├─com.fasterxml.jackson.datatype:jackson-datatype-jdk8:2.11.0
      │ ├─com.fasterxml.jackson.datatype:jackson-datatype-jsr310:2.11.0
      │ ├─com.fasterxml.jackson.module:jackson-module-parameter-names:2.11.0
      ├─org.springframework.boot:spring-boot-starter-tomcat:2.3.1.RELEASE
      ├─org.springframework:spring-web:5.2.7.RELEASE
      └─org.springframework:spring-webmvc:5.2.7.RELEASE
      ```

***
#### ref.
[spring과 spring boot의 차이](https://annajinee.tistory.com/20)  
[spring/컨테이너](http://www.incodom.kr/spring/%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88)  
[[Spring/링크] Spring(MVC) 와 Spring Boot의 차이](https://it-and-life.tistory.com/276)  
[Spring Boot vs. Spring MVC vs. Spring 의 비교](http://blog.naver.com/PostView.nhn?blogId=sthwin&logNo=221271008423&parentCategoryNo=&categoryNo=50&viewDate=&isShowPopularPosts=true&from=search)  