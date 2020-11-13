## **WAR**(WebApplication Archive)
- Web Application저장소라는 뜻으로 Web Application을 압축해 저장해 놓은 파일이다.
- WAS에서 구동 될 수 있는 구조를 담고 있다.
#### 배포
- Tomcat을 기준으로 세가지 배포 방법이 있다.  
  1. Web Application Project 그대로 복사하여 WAS webapps 폴더 하위에 복사하여 배포
  2. Project.war로 압축하여 webapps 폴더 하위에 복사한 후 Tomcat을 기동하여 자동 배포
  3. Tomcat 관리자 페이지에서 Project.war 파일을 등록하여 자동으로 배포
- 1번은 local에서 테스트를 할 경우에 적합하고 2,3번은 운영 서버로 .war파일만 옮겨 배포하는 경우에 적합하다.


***
##### ref.
[was](https://dololak.tistory.com/31)