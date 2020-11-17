| |Thymeleaf|jsp|
|--|--|--|
||Thymeleaf는 html파일을 가져와서 파싱해서 분석 후 정해진 위치에 데이터를 치환해서 웹 페이지를 생성한다.|서블릿으로 변환되어 실행이 되어진다. |
||Thymeleaf는 자바코드를 사용할 수 없고, jsp에서 처럼 커스텀 태그와 같은 기능도 없다.|JSP 내에서 자바 코드를 사용할 수 있다.|
|장점|페이지를 생성하는데 필요한 정보를 태그의 속성으로 넣고 remove 속성을 이용해서 실제 생성될 페이지에서는 제거될 태그를 넣을 수 있어서 페이지의 프로토타입을 제공할 수 있다. 즉, 톰캣 같은 웹서버를 실행하지 않고 오프라인에서 수정을 할 수 있다|Java Code를 사용할 수 있어 뭐든지 할 수 있다.|
|단점|--|JSP에 비즈니스 로직을 넣으면 디버깅 및 유지보수가 힘들 수도 있다.|

[스프링 프레임워크 뷰로 사용되는 Thymeleaf 와 jsp 의 비교](https://offbyone.tistory.com/410)  
[Thymeleaf 간단 소개](https://webfirewood.tistory.com/96)  
[ThymeleafXML 설정](https://luigeesmansion.tistory.com/13)