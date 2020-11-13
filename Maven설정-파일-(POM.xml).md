```XML
<project>
  <!-- *기본 설정* -->
  <modelVersion>4.0.0</modelVersion>       //POM 모델의 버전
  <groupId>com.project.board</groupId>     //조직의 고유 id
  <artifactId>board</artifactId>           //groupId 내의 프로젝트 고유 식별 id
  <version>0.0.1-SNAPSHOT</version>        //프로젝트의 버전, 접미사로 SNAPSHOT 사용 가능
  <packaging>war</packaging>               //프로젝트 패키징 방식
  <description>Board project</description> //프로젝트 설명
  <!-- Spring boot 설정 -->
  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>2.3.1.RELEASE</version>
    <relativePath/> <!-- lookup parent from repository -->
  </parent>

  <!-- *프로퍼티 설정* -->
  <properties>
    <java.version>11</java.version>
    <source-encoding>UTF-8</source-encoding>
    <resource-encoding>UTF-8</resource-encoding>
  </properties>



  <!-- *저장소 설정* -->
  <!-- 외부 프로젝트 사용이 필요한 경우, 해당 프로젝트가 포함되어 있는 저장소의 주소를 작성한다. -->
  <!-- 아래는 Spring의 repo를 사용한다. -->
  <repositories>
    <repository>
      <id>spring-milestones</id>
      <name>Spring Milestones</name>
      <url>https://repo.spring.io/milestone</url>
    </repository>
    <repository>
      <id>spring-snapshots</id>
      <name>Spring Snapshots</name>
      <url>https://repo.spring.io/snapshot</url>
      <snapshots>
        <enabled>true</enabled>
      </snapshots>
    </repository>
  </repositories>


  <!-- *의존성 설정* -->
  <!-- repositoriy에 등록되어 있는 외부의 프로젝트를 사용하고자 하는 경우 해당 프로젝트의 dependency를 작성한다. -->
  <dependencies>
    <dependency>
      <groupId>org.springframework</groupId>
      <artifactId>spring-core</artifactId>
      <version>${spring-framework.version}</version>
    </dependency>
  </dependencies>

  <!-- *플러그인 저장소 설정* -->
  <!-- 플러그인을 사용하고자 하는 경우 해당 플러그인이 저장되어있는 저장소를 작성한다. -->
  <!-- 아래는 Spring의 repo를 사용한다. -->
  <pluginRepositories>
    <pluginRepository>
      <id>spring-milestones</id>
      <name>Spring Milestones</name>
      <url>https://repo.spring.io/milestone</url>
    </pluginRepository>
    <pluginRepository>
      <id>spring-snapshots</id>
      <name>Spring Snapshots</name>
      <url>https://repo.spring.io/snapshot</url>
        <snapshots>
          <enabled>true</enabled>
        </snapshots>
    </pluginRepository>
  </pluginRepositories>

  <!-- *리포팅 설정*  -->
  <!--외부 플러그인을 사용하여 코드에 대한 여러가지 검사를 수행할 수 있다.  ex) checkstyle, codeInspection check 등 -->
  <reporting>
    <plugins>
      <!-- maven-pmd-plugin은 codeInspection을 체크하는 플러그인이다. -->
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-pmd-plugin</artifactId>
        <version>2.3</version>
        <configuration>
          <linkXref>true</linkXref>
          <sourceEncoding>utf-8</sourceEncoding>
          <minimumTokens>100</minimumTokens>
          <targetJdk>1.5</targetJdk>
        </configuration>
      </plugin>
    </plugins>
  </reporting>


  <!-- *프로파일 설정* -->
  <!-- 환경에 따라 세팅을  다르게 할 필요가 있을 때 사용한다. ex) local 환경과 서버 환경에서의 배포 경로를 다르게 하는 경우 -->
  <profiles>
    <profile>
      <id>local</id>
      <activation>
        <activeByDefault>true</activeByDefault> // default
      </activation>
      <properties>
        <env>local</env>
        <deploy-dir>target/m2e-wtp/web-resources</deploy-dir>
      </properties>
    </profile>
    <profile>
      <id>test</id>
      <properties>
        <env>alpha</env>
        <deploy-dir>target/classes</deploy-dir>
        <maven.test.skip>false</maven.test.skip>
      </properties>
    </profile> 
  </profiles>
 
  <!-- *빌드 설정* -->
  <!-- 빌드시 사용하고자 하는 플러그인 등록, 소스 및 자원의 경로 지정 등을 설정한다.  ->
  <build>

    <!-- *플러그인 설정* -->
    <plugins>

      <!--  maven-resources-plugin 을 사용하면, 필터링 사용이 가능하다.-->
      <!-- 아래에서는 filtering이 true인 경우 해당 프로파일에 설정된 변수인 "env"의 경로에 있는 리소스를 사용하게 된다.-->
      <!--  이를 활용해 환경에 따라 다른 DB를 보게 하거나, 로그 출력 방식을 다르게 잡을 수 있다. -->
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-resources-plugin</artifactId>
        <version>2.6</version>
        <configuration>
        <encoding>UTF-8</encoding>
        <!--p12 확장자를 가진 파일은 필터링 제외-->
        <nonFilteredFileExtensions>
          <nonFilteredFileExtension>p12</nonFilteredFileExtension> 
        </nonFilteredFileExtensions>
        </configuration>
      </plugin>


      <!-- maven-clean-plugin 사용 목적은 빌드 시 생성되는 파일들을 지우는 것이다.-->
      <!-- clean goal 실행시, 디폴트로 project.build.directory, project.build.outputDirectory, project.build.outputDirectory, project.build.testOutputDirectory, project.reporting.outputDirectory를 삭제한다.-->
      <!-- filesets 설정을 통해 삭제 대상 추가 및 제외가 가능하다.-->
      <plugin>
        <artifactId>maven-clean-plugin</artifactId>
        <version>2.5</version>
        <configuration>
          <filesets>
            <fileset>
              <directory>${deploy-dir}/WEB-INF/lib</directory>
              <includes>
                <include>*.jar</include>
              </includes>
            </fileset>
            <fileset>
              <directory>${deploy-dir}/WEB-INF/classes</directory>
              <includes>
                <include>**/*</include>
              </includes>
            </fileset>
            <fileset>
              <directory>${deploy-dir}/WEB-INF</directory>
              <includes>
                <include>web.xml</include>
              </includes>
            </fileset>
          </filesets>
        </configuration>
      </plugin>

      <!-- maven-compiler-plugin은 컴파일시 사용되는 플러그인이다.-->
      <!-- 사용하고 있는 jdk 버전을 넣어준다.-->
      <plugin>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.1</version>
        <configuration>
          <source>${jdk-version}</source>
          <target>${jdk-version}</target>
          <encoding>${source-encoding}</encoding>
        </configuration>
      </plugin>

      <!-- maven-war-plugin은 package 실행시 war 파일을 생성하는 과정을 관장한다.-->
      <!-- 아래의 설정을 통해 webResources>resource>directory의 파일들을 targetPath인 WEB-INF 디렉토리에 복사한다.-->
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-war-plugin</artifactId>
        <version>2.4</version>
        <configuration>
          <webXml>${deploy-dir}/WEB-INF/web.xml</webXml>
          <encoding>UTF-8</encoding>
          <overwrite>true</overwrite>
          <filters>
            <filter>src/main/resources-${env}/build.properties</filter>
          </filters>
          <webResources>
            <resource>
              <directory>src/main/webapp/WEB-INF</directory>
              <includes>
                <include>web.xml</include>
              </includes>
              <targetPath>WEB-INF</targetPath>
              <filtering>true</filtering>
            </resource>
          </webResources>
        </configuration>
      </plugin>

      <!-- maven-surefire-plugin은 test시, 유닛 테스트를 실행하는데 사용된다.-->
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-surefire-plugin</artifactId>
        <version>2.4.2</version>
        <configuration>
          <testFailureIgnore>true</testFailureIgnore>
          <excludes>
            <exclude>**/integration/**/*Test.java</exclude>
          </excludes>
        </configuration>
      </plugin>
    </plugins>

    <!-- *리소스 경로 지정*-->
    <!-- applicationContext.xml 파일과 같은 설정 파일의 경로를 지정한다.-->
    <resources>
    <!-- 공통 사용 리소스-->
      <resource>
        <filtering>true</filtering>
        <directory>src/main/resources</directory>
        <includes>
          <include>*.xml</include>
          <include>**</include>
        </includes>
      </resource>

      <!-- 환경별 사용 리소스-->
      <resource>
        <filtering>true</filtering>
        <directory>src/main/resources-${env}</directory>
      </resource>
    </resources>

    <filters>
      <!-- maven-resources-plugin을 적용하고, 아래의 필터를 적용하면 빌드 시점에 <resource> 중 필터링 true인 것들을 대상으로 ${...} 변수를 찾아 할당하게 된다.-->
      <filter>src/main/resources-${env}/build.properties</filter>
    </filters>

  </bulid>

</project>

```

### Dependency

```xml
<dependency>
  <groupId>junit</groupId>
  <artifactId>junit</artifactId>
  <version>4.7</version>
  <type>jar</type>
  <scope>test</scope>
  <optional>true</optional>
</dependency>
```
> - `groupId`와 `artifactId`는 dependency 라이브러리를 불러들이기 위한 필수 요소이다.  
> - `version`은 동일한 artifact를 가지는 라이브러리중 어떤 버전을 가져올지 설정하는 항목이다.  
> - `type`은 라이브러리 유형이고 기본값은 **jar** 이다. ( **ejb-client** , **test-jar** 등 여러 유형이 존재한다.)  
>   - `scope`는 라이브러리가 적용될 범위를 설정하는 항목이다.  
>   - `compile`(defualt) : 모든 class 경로에서 사용할 수 있고 Complie 및 배포시에 사용된다. 또한, 해당 프로젝트에 종속된 다른 프로젝트에도 적용될 수 있다.  
>   - `provided` : JDK 혹은 Container가 Runtime시에만 라이브러리를 사용한다. Complie 및 Test에서만 사용할 수 있으며 배포시에는 빠진다.  
>   - `rumtime` : Complie시 사용되지 않고 실행될 때에만 사용된다. Rumtime과 Test경로에서는 있지만 Compile Class 경로에는 존재하지 않는다.  
>   - `test` : test시에만 사용된다.  
>   - `system` : provided와 유사하나 저장소가 아닌 직접 관리하는 JAR를 추가한다. `system` 범위를 사용하는 경우 dependency 설정에 `systemPath`를 추가해야 한다.  
> - `optional` : 다른 프로젝트에 의존성을 가진 경우에 사용할지 여부를 선택, 의존성 정보를 다른 프로젝트에게 전달하고 싶지 않다면 `true`로 설정한다.

#### ref
[출처_pom.xml](https://m.blog.naver.com/PostView.nhn?blogId=duco777&logNo=220909387300&proxyReferer=https:%2F%2Fwww.google.com%2F)  
[출처_Dependency설명](https://ojava.tistory.com/147)
