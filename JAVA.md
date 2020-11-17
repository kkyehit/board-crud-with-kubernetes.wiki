```
javac <JAVA FILE NAME>  
```  
> .class 파일 생성
> `-d`옵션을 주면 Package에 맞게 Directory가 생성되고 하위에 .class 파일이 생성된다.
```  
java <CLASS FILE NAME>  
```  
> .class 파일 실행

#### Package가 com.project.board인 경우  
```
java com/project/board/<CLASS FILE NAME>
```  
또는  
```
java com.project.board.<CLASS FILE NAME>
```  
> Package 경로에 파일이 있어야 한다.  

```
cd com/project/board/
java <CLASS FILE NAME>  
```  
> 위와 같이 실행하면 `NoClassDefFoundError`가 발생한다. 

#### Classpath
- classpath란 Class 파일를 찾기 위한 경로이다. 즉, JVM이 프로그램을 실행할 때, classpath을 찾는 데 기준이 되는 파일 경로를 말하는 것이다. 
- 소스 코드(.java로 끝나는 파일)를 컴파일하면 소스 코드가 “Byte Code”(바이너리 형태의 .class 파일)로 변환된다. java runtime(java 또는 jre)으로 이 .class 파일에 포함된 명령을 실행하려면, 먼저 이 파일을 찾을 수 있어야 한다. 이때 .class 파일을 찾을 때 classpath에 지정된 경로를 사용한다. 
- classpath는 .class 파일이 포함된 디렉토리와 파일을 콜론(;)으로 구분한 목록이다. java runtime은 이 classpath에 지정된 경로를 모두 검색해서 특정 클래스에 대한 .class 파일을 찾는다. .class 파일을 찾으면 첫 번째로 찾은 파일을 사용한다.
- classpath를 지정할 수 있는 두 가지 방법이 있다. 하나는 환경 변수 CLASSPATH를 사용하는 방법이고, 또 하나는 java runtime에 -classpath 플래그를 사용하는 방법이다
- JVM은 CLASSPATH의 경로를 확인하여 라이브러리 클래스들의 위치를 참조하게 된다. 그러나 J2JDK 버전부터는 \jre\lib\ext 폴더에 필요한 클래스 라이브러리들을 복사해 놓으면 사용이 가능하여 특별한 경우가 아니면 설정을 하지 않는다.  


#### 터미널 환경에서 .jar 파일 생성  
1. test 파일 생성  
```java
// com\project\board\myClass.java
package com.project.board;

import com.project.board.Test.TestClass;

public class myClass{
 	public static void main(String[] args){
		System.out.println("Hi");
		TestClass testClass = new TestClass();
		testClass.doTest();
	}
}
```  


```java
// com\project\board\Test\TestClass
package com.project.board.Test;

public class TestClass{
	public void doTest(){
		System.out.println("doTest()");	
	}
}
```  
2. Javac 로 compile하기  
```
 javac com/project/board/myClass.java
```  
결과
``` 
└─com
    └─project
        └─board
            │  myClass.class
            │  myClass.java
            │
            └─Test
                    TestClass.class
                    TestClass.java 
```  
3. manifest.txt 생성  
- manifest.txt  
```
Main-class: com.project.board.myClass
```  

4. jar 명령어 실행  
```  
jar -cvmf manifest.txt Test1.jar com/project/board/myClass.class com/project/board/Test/TestClass.class
```

5. java -jar로 실행  
```
java -jar Test1.jar
```

#### Test1.jar 파일구성  
```
Test1:.
├─com
│  └─project
│      └─board
│          │  myClass.class
│          │
│          └─Test
│                  TestClass.class
│
└─META-INF
        MANIFEST.MF
```

#### MANIFEST.MF 파일 내용  
```
Manifest-Version: 1.0
Created-By: 11.0.9 (Oracle Corporation)
Main-class: com.project.board.myClass

```

***
[자바 클래스패스(classpath)란?](https://effectivesquid.tistory.com/entry/%EC%9E%90%EB%B0%94-%ED%81%B4%EB%9E%98%EC%8A%A4%ED%8C%A8%EC%8A%A4classpath%EB%9E%80)  
[터미널, 콘솔 환경에서 jar파일 만들기](https://korbillgates.tistory.com/168)  
[자바 환경변수](https://hyoje420.tistory.com/7)