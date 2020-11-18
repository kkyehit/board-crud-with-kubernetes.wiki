### dependency
```xml
<dependency> 
  <groupId>org.springframework.boot</groupId> 
  <artifactId>spring-boot-starter-thymeleaf</artifactId> 
</dependency>
```

### directory
- 기본 경로

```
src  
└─ main  
   └─ resource  
      └─ templates  
         └─ thymeleaf  
```

### application.yaml

```yaml
#JSP와 같이 사용할 경우 뷰 구분을 위해 컨트롤러가 뷰 이름을 반환할때 thymeleaf/ 로 시작하면 타임리프로 처리하도록 view-names 지정

spring:
  thymeleaf:
    view-names: thymeleaf/* 
    prefix: classpath:/templates/ 
    suffix: .html 
#thymeleaf를 사용하다 수정 사항이 생길 때 수정을 하면 재시작을 해줘야 한다. 이를 무시하고 브라우저 새로고침시 수정사항 반영을 취해 cache=false 설정(운영시는 true)  
    cache: false 
    check-template-location: true
```

### thymeleaf.html

```html
<html lang="ko" xmlns:th="http://www.thymeleaf.org">
 <head>
  <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
  <title>Hello thymeleaf</title>
 </head>
 <body>
  <h1>Hello thymeleaf</h1>
  <h2>name = <span th:text="${testModel.name}"></span></h2>
  <h3>id = <span th:text="${testModel.id}"></span></h3> 
 </body>
</html>
```

출처: [갓대희의 작은공간](https://goddaehee.tistory.com/204)   
[Thymeleaf 사용 소감](https://blog.outsider.ne.kr/969)  
[Introduction to Using Thymeleaf in Spring](https://www.baeldung.com/thymeleaf-in-spring-mvc)