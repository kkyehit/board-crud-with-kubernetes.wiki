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


### Displaying ModelAttribute
#### 간단한 Attribute  
```java
model.addAttribute("serverTime", dateFormat.format(new Date()));
```  
> "serverTime" 이름으로 Model attribute를 추가한다.  
```HTML
Current time is <span th:text="${serverTime}" />
```  
> 결과는 Current time is <서버시간> 이다.  

#### Collection Attribute
``` java
public class Student implements Serializable {
    private Integer id;
    private String name;
    // standard getters and setters
}
```  
> Student model class를 정의한다.  
```java
List<Student> students = new ArrayList<Student>();
// logic to build student data
model.addAttribute("students", students);
```
> "students" 이름으로 Model attribute를 추가한다.  
```HTML
<tbody>
    <tr th:each="student: ${students}">
        <td th:text="${student.id}" />
        <td th:text="${student.name}" />
    </tr>
</tbody>
```
> 각 요소별로 Table 형태로 출력

### 조건문
|||
|--|--|
|th:if=”${condition}” |조건을 만족하면 view의 section을 보여준다.|
|th:unless=”${condition}” |조건을 만족하지 않으면 view의 section을 보여준다.|
|th:switch=|조건에 맞는 view를 보여주기 위해 사용한다.|
|th:case= |switch문의 인자와 값이 맞으면 view를 보여준다.|

### 사용자의 입력 다루기
```html
<form action="#" th:action="@{/saveStudent}" th:object="${student}" method="post">
    <table border="1">
        <tr>
            <td><label th:text="#{msg.id}" /></td>
            <td><input type="number" th:field="*{id}" /></td>
        </tr>
        <tr>
            <td><label th:text="#{msg.name}" /></td>
            <td><input type="text" th:field="*{name}" /></td>
        </tr>
        <tr>
            <td><input type="submit" value="Submit" /></td>
        </tr>
    </table>
</form>
```  
> th:action=”@{url}” 과 th:object=”${object}” 속성을 사용해 Form input을 핸들링 할 수 있다.
> th:action는 URL을 제공하기 위해 사용하고 th:object 제출된 form이 어떤 객체에 바인됭 될 지 결정한다.
> th:field=”*{name}”은 객체의 각각의 속성에 맞게 매핑하기 위해 사용한다.  
```java
@Controller
public class StudentController {
    @RequestMapping(value = "/saveStudent", method = RequestMethod.POST)
    public String saveStudent(@ModelAttribute Student student, BindingResult errors, Model model) {
        // logic to process input data
    }
}
```  
> @ModelAttribute은 form field와 object를 바인드한다.

> SpringInputGeneralFieldTagProcessor과 관련된 에러가 났다.
>   -getter() setter() 를 추가해야 한다.
> Html을 제공하는 Controller에서 새로운 student 객체를 Model에 추가시켜 view를 구성해야 한다.
```
    @RequestMapping(value = "/addStudentPage", method = RequestMethod.GET)
    public String addStudentPage(Model model){
        model.addAttribute("student", new Student);
        return "addStudent.html";
    }
```


### 유효성 검사  
```html
<ul>
    <li th:each="err : ${#fields.errors('id')}" th:text="${err}" />
    <li th:each="err : ${#fields.errors('name')}" th:text="${err}" />
</ul>
```  
> #fields.hasErrors(["Field name"])는 필드에 validation error가 있는지 검사한다.
> #fields.errors(["Field name"])는 특정 필드에 대한 오류를 표시한다.
> ["Field name"]에는 "all" 이나 "*"을 사용할 수 있다. 또한, global을 사용할 수 있다.  
```html
<ul>
    <li th:errors="*{id}" />
    <li th:errors="*{name}" />
</ul>
```  
>  th:errors=""는 #fields.errors(["Field name"])와 같은 역할을 할 수 있다.

### 변환
> 이중 대괄호 구문 {{}}은 표시 할 데이터의 형식을 지정하는 데 사용된다.

### 변수와 링크 사용
```HTML
<td colspan="3">
  <center th:with="prev=${pageNum - 1}, next=${pageNum + 1}">
    <a th:href="@{/web/boards(pageNum=${prev})}">prev</a>
    <a th:text="${pageNum}"></a>
    <a th:href="@{/web/boards(pageNum=${next})}">next</a>
  </center>
</td>
```  
> th:with는 값을 정의한다.
> th:href는 링크를 생성한다.


 
출처: [갓대희의 작은공간](https://goddaehee.tistory.com/204)   
[Thymeleaf 사용 소감](https://blog.outsider.ne.kr/969)  
[Introduction to Using Thymeleaf in Spring](https://www.baeldung.com/thymeleaf-in-spring-mvc)
[Massage Source](https://victorydntmd.tistory.com/340)
[thymeleaf 사용법 정리 - 1 ](https://cyberx.tistory.com/132)  
[thymeleaf3.0 doc](https://www.thymeleaf.org/doc/tutorials/3.0/usingthymeleaf.html#introducing-thymeleaf)   
[thymeleaf2.0 doc](https://www.thymeleaf.org/doc/tutorials/2.1/usingthymeleaf.html#overall-architecture)