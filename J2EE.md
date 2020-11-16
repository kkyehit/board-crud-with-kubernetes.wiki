## J2EE(Java Platform, Enterprise Edition)
- `J2EE`는 분산 엔터프라이즈 애플리케이션을 개발하기 위한 플랫폼이다.

#### 구성요소
  1. `Servlet` : 클라이언트가 보내는 HTTP 요청을 처리하는 서버측 자바 프로그램이며, `Servlet 엔진`이 있어야 합니다.
  1. `JSP(Java Server Pages)`: HTML이나 Java 코드를 써서 사용자에게 정보를 보여 줍니다. JSP가 처음 실행될 때 `Servlet 엔진`이 이것을 Servlet으로 컴파일시켜서 내부적으로는 Servlet으로 동작합니다. 
  1. `EJB(Enterprise Java Beans)` : Java에서 제공하는 분산 컴포넌트 기술로 비즈니스 로직이나 데이터, 메시지를 처리할 수 있습니다.  
    - `Multi-tier`의 분산형 객체지향 JAVA 어플리케이션을 개발하고 보급하기 위한 컴포넌트 아키텍쳐입니다.
  1. `Remote Method Invocation(RMI)`: 프록시를 써서 원격에 있는 Java 객체의 메소드를 실행시키기 위한기술입니다.
  1. `Java Naming DirectoryInterface (JNDI)`: 자바 기술로 만들어진 객체에 이름을 붙여 찾을 수 있도록 단일한인터페이스를 제공합니다.
  1. `Java Database Connector(JDBC)`: 여러 종류의 데이터베이스 시스템에 접근하는 단일한 인터페이스를 제공합니다. 각각의 데이터베이스에 맞는 JDBC 드라이버가 있어야 합니다.
  1. `Java Connector Architecture(JCA)`: 이기종 플랫폼을 통합할 수 있도록 플랫폼 독립적인 인터페이스를 제공합니다.
  1. `Java Message Service (JMS)`: 여러 가지 메시징 시스템에 대한 플랫폼 독립적인 인터페이스를 제공합니다.

[J2EE 이해하기](http://www.libqa.com/wiki/171)