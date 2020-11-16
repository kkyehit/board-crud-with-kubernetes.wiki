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

[Tomcat의 설정과 동작](https://kchanguk.tistory.com/4)