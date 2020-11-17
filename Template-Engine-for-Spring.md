[Template Engine for Spring](https://www.baeldung.com/spring-template-engines)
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
만약 Spring Boot에 파일을 추가하는 경우 ApplicationConfiguration class를 대신  application.properties 파일에서 속성을 정의 할 수 있다.  
```xml
spring.mvc.view.prefix: /WEB-INF/views/
spring.mvc.view.suffix: .jsp
```  
이 속성을 바탕으로 Spring Boot는 필요한 ViewResolver를 자동으로 구성한다.