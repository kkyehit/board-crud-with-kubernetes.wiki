[Template Engine for Spring](https://www.baeldung.com/spring-template-engines)  
[Introduction to Using Thymeleaf in Spring](https://www.baeldung.com/thymeleaf-in-spring-mvc)
1. 개요  
Spring Web Framework는 MVC 패턴을 기반으로 구축되었다. 이를 통해 JSP에서 다양한 Template Engine에 이르기까지 다양한 View 기술을 사용할 수 있다.  
이 글에서는 Spring에서 사용하는 주된 Template Engine에 대해 살펴본다.

2. Spring View Technologies  
각각의 View Type을 Rendering 하기 위해 각 View 기술에 해당하는 ViewResolver Bean을 정의해야 한다. 이는 일반적으로 JSP 파일을 반환하는 것과 동일한 방식으로 @Controller mapping method에서 view 이름을 반환 할 수 있음을 의미한다. 다음 섹션에서는 Java Server Pages와 같은 전통적인 기술과 Spring에서 사용할 수 있는 기본 Template Engine인 Thymeleaf, Groovy, FreeMarker, Jade에 대해 살펴 본다.

3. Java Server Page   
JSP는 Spring에서 기본적으로 지원된다. (out-of-the-box: 별도의 설치나 구성이 필요 없이 바로 사용할 수 있는) JSP 파일을 Rendering 하기 위해 사용되는 ViewResolver bean의 type은 InternalResourceViewResolver이다.

```Java
@EnableWebMvc
@Configuration
public class ApplicationConfiguration implements WebMvcConfigurer {
    @Bean
    public ViewResolver jspViewResolver() {
        InternalResourceViewResolver bean = new InternalResourceViewResolver();
        bean.setPrefix("/WEB-INF/views/");
        bean.setSuffix(".jsp");
        return bean;
    }
}
```  
다음으로  /WEB-INF/views 에 JSP 파일을 위치시킨다.
만약 Spring Boot에 파일을 추가하는 경우 ApplicationConfiguration class 대신  application.properties 파일에서 속성을 정의 할 수 있다.  
```xml
spring.mvc.view.prefix: /WEB-INF/views/
spring.mvc.view.suffix: .jsp
```  
이 속성을 바탕으로 Spring Boot는 필요한 ViewResolver를 자동으로 구성한다.  
4. Thymeleaf  
Thymeleaf는 HTML, XML, Text, Javascript, CSS 파일을 처리할 수 있는 Template Engine이다. 다른 Template Engine과는 달리 Template을 프로토타입으로 사용할 수 있다. 즉, 정적 파일로 볼 수 있다. (Back-end 없이 prototype으로 만들 수 있어 JSP와 같은 Template Engine에 비해 매우 빠르다.)  
Spring에서 Thymeleaf를 사용하기 위해서는 thymeleaf과 thymeleaf-spring5 dependency를 추가해야 한다.
```xml
<dependency>
    <groupId>org.thymeleaf</groupId>
    <artifactId>thymeleaf</artifactId>
    <version>3.0.11.RELEASE</version>
</dependency>
<dependency>
    <groupId>org.thymeleaf</groupId>
    <artifactId>thymeleaf-spring5</artifactId>
    <version>3.0.11.RELEASE</version>
</dependency>
```  
Spring4 프로젝트인 경우 thymeleaf-spring5 대신 thymeleaf-spring4를 추가한다.  
다음으로 SpringTemplateEngine Bean과 view 파일의 위치와 타입을 서숭하는 TemplateResolver bean 구성을 추가한다.  
```java
@Configuration
@EnableWebMvc
public class ThymeleafConfiguration {
 
    @Bean
    public SpringTemplateEngine templateEngine() {
        SpringTemplateEngine templateEngine = new SpringTemplateEngine();
        templateEngine.setTemplateResolver(thymeleafTemplateResolver());
        return templateEngine;
    }
 
    @Bean
    public SpringResourceTemplateResolver thymeleafTemplateResolver() {
        SpringResourceTemplateResolver templateResolver 
          = new SpringResourceTemplateResolver();
        templateResolver.setPrefix("/WEB-INF/views/");
        templateResolver.setSuffix(".html");
        templateResolver.setTemplateMode("HTML5");
        return templateResolver;
    }
}  
```  
templateResolver bean은 webapp안에서 view page를 찾기 위한 prefix와 suffix를 속성을 가지고 있다.  
Spring MVC에서 ViewResolver interface는 Controller가 반환한 view 이름과 실제 view object를 매핑한다.  
ThymeleafViewResolver는 ViewResolver interface를 구현하고 어떤 Thymeleaf view를 rendering 할지 결정하기 위해 사용한다.
그리고 ThymeleafViewResolver 타입의 ViewResolver bean이 필요하다
```java
@Bean
public ThymeleafViewResolver thymeleafViewResolver() {
    ThymeleafViewResolver viewResolver = new ThymeleafViewResolver();
    viewResolver.setTemplateEngine(templateEngine());
    return viewResolver;
}  
```    
WEB-INF/views에 HTML 파일을 추가한다.
```HTML  
<html>
    <head>
        <meta charset="ISO-8859-1" />
        <title>User Registration</title>
    </head>
    <body>
        <form action="#" th:action="@{/register}" 
          th:object="${user}" method="post">
            Email:<input type="text" th:field="*{email}" />
            Password:<input type="password" th:field="*{password}" />
            <input type="submit" value="Submit" />
        </form>
    </body>
</html>
```  
Spring boot에서는 spring-boot-starter-thymeleaf 의존성을 사용해 thymeleaf에 대한 자동 구성을 할 수 있다.
기본값으로 HTML파일은 resources/templates에 위치한다.
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-thymeleaf</artifactId>
    <version>2.3.3.RELEASE</version>
</dependency>
```

5. FreeMarker
FreeMarker는 Apache Software Foundation에서 구현한 자바 기반의 Template Engine이다. FreeMarker Template 언어를 이용하여 작성된 template file을 기반으로 web page, source code, xml 파일 등을 생성할 수 있다.  
project에서 template을 사용하기 위해 freemarker dependency를 추가해야한다.
```xml
<dependency>
    <groupId>org.freemarker</groupId>
    <artifactId>freemarker</artifactId>
    <version>2.3.23</version>
</dependency>
```  
```xml
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context-support</artifactId>
    <version>5.2.8.RELEASE</version>
</dependency>
```  
Spring MVC에서 FreeMarker를 사용하기 위해 template 파일의 위치를 기술한 FreemarkerConfigurer bean를 정의해야 한다.
```Java
@Configuration
@EnableWebMvc
public class FreemarkerConfiguration {
 
    @Bean 
    public FreeMarkerConfigurer freemarkerConfig() { 
        FreeMarkerConfigurer freeMarkerConfigurer = new FreeMarkerConfigurer(); 
        freeMarkerConfigurer.setTemplateLoaderPath("/WEB-INF/views/");
        return freeMarkerConfigurer; 
    }
}
```  
그리고 FreeMarkerViewResolver타입의 ViewResolver bean을 정의한다.
```java
@Bean 
public FreeMarkerViewResolver freemarkerViewResolver() { 
    FreeMarkerViewResolver resolver = new FreeMarkerViewResolver(); 
    resolver.setCache(true); 
    resolver.setPrefix(""); 
    resolver.setSuffix(".ftl"); 
    return resolver; 
}
```  
FreeMarker를 이용해서 WEB-INF/views에 HTML template을 생성한다.
```HTML
<#import "/spring.ftl" as spring/>
<html>
    <head>
        <meta charset="ISO-8859-1" />
        <title>User Registration</title>
    </head>
    <body>
        <form action="register" method="post">
            <@spring.bind path="user" />
            Email: <@spring.formInput "user.email"/>
            Password: <@spring.formPasswordInput "user.password"/>
            <input type="submit" value="Submit" />
        </form>
    </body>
</html>
```
SpringBoot의 경우 spring-boot-starter-freemarker만 추가하면 된다.
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-freemarker</artifactId>
    <version>2.3.3.RELEASE</version>
</dependency>
```
