# 19.1 배포 옵션
### 스프링 부트 애플리케이션은 다음 몇 가지 방법으로 빌드하고 실행할 수 있다.
### STS 나 IntelliJ IDEA 등의 IDE 에서 애플리케이션을 빌드하고 실행한다. 
### 메이븐 spring:run이나 그래들 bootRun 태스크를 사용하여 명령행에서 애플리케이션을 빌드하고 실행한다.
### 메이븐이나 그래들을 사용해서 실행 가능한 JAR 파일(명령행에서 실행되거나 클라우드에 배포될 수 있음)을 생성한다.   
> IDE나 메이븐 및 그래들을 사용한 애플리케이션 실행은 프로덕션 환경에는 고려할 수 없음
> 실행 가능 JAR 파일이나 자바 WAR 파일은 프로덕션 환경에서 애플리케이션읇 배포하는 확실한 방법

[파일 타입]
* https://ifuwanna.tistory.com/224

### 자버 애플리케이션 서버에 배포하기 (WAR 파일)
ex) 톰캣, 웹스피어, 웹로직 등의 웹서버 또는 자바 애플리케이션 서버에 애플리케이션을 빌드  (실행시 WAS, 웹서버가 필요함)
[참고 자료 - Springboot에서 jar에서 war 파일을 만들게 설정 변경하기]
* https://hue9010.github.io/spring/springboot-war/

### 클라우드에 배포하기
여러 클라우드 플랫폼으로 애플리케이션을 배포한다면 실행 가능한 JAR 파일 배포가 최상의 선택 

### 19.3 클라우드 파운드리에 JAR 파일 푸시하기
* 클라우드 애플리케이션을 배포하는 것이 자체적인 데이터 센터를 운영하는 것에 비해 설득력이 있고 비용 효율적인 대안
* PaaS - platform as a service (인터넷으로 애플리케이션 설계/개발/배포를 할 때 필요한 하드에어와 소프트웨어를 제공하는 플랫폼)를 제공하는 클라우드가 대세다. 
* 몇 가지 부가 서비스(예를 들어 데이터베이스나 메세지 브로커)와 함께 미리 구축된 애플리케이션 배포 플랫폼을 제공하여 우리 애플리케이션과 결합한다.
* 또한 우리 애플리케이션의 실행 인스턴스를 추가 또는 제거하여 규모 확장(또는 축소)을 쉽고 빠르게 해준다. 

#### 클라우드 파운드리는 애플리케이션의 개발, 배포, 확장을 위한 오픈소스/멀티 클라우드 PaaS 플랫폼이며, 클라우드 파운드리 재단에 의해 최초 개발되었다. 
> 상용 버전은 스프링 플랫폼의 프레임워크와 다른 라이브러리를 주관하는 피보탈사에서 제공한다. 
> 식자재 서비스 애플리케이션을 빌드하고 PWS(pivotal Web Services)에 배포 

* PWS를 사용하려면 계정을 등록해야 하며 계정이 등록되면 아래에서 cf 명령행 도구를 다운로드하여 설치
* cf 명령행 도구를 사용하여 클라우드 파운드리에 애플리케이션을 푸시한다.
[명령행 도구 download]
* https://console.run.pivotal.io/tools
```java
$ mvn  package
````

```java
$ gradlew build
````

```java
$ cf push ibngredient-service -p target/ingredient-service-0.0.19-SNAPSHOT.jar
````
### 19.4 도커 컨테이너에서 스프링 부트 실행하기 
* 도커는 클라우드에서 모든 종류의 애플리케이션을 배포하는 사실상의 표준이 되었다.  
* 도커로 생성되는 것과 같은 컨테이너 애플리케이션의 아이디어는 실세계의 컨테이너에서 비롯되었다. 
* 선적 물품을 담는 모든 컨테이너는 내용물과 무관하게 표준화된 크기와 형태를 갖는다. 따라서 컨테이너는 쉽게 배에 쌓아 올리거나 기차나 트럭으로 운반할 수 있다. 
* 이와 유사한 방법으로 컨테이너 애플리케이션은 공통된 컨테이너 형식을 공유하므로 컨테이너에 포함된 애플리케이션과 무관하게 어디서든 배포 및 실행할 수 있다. 

### 도커 이미지 생성 (도커의 3가지 기억하자 - dockerfile, image, container)
[도커 기본]
*  https://youtu.be/1I3xDzFPxJ4

[도커 get started]
* https://www.docker.com/get-started
> 다운로드 후 hub 로그인 

* Spotify(스포티파이)의 메이븐 플러그인을 사용하면 스프링 부트 빌드의 결과를 더 쉽게 도커 컨테이너로 생성할 수 있다. 
```java
<build>
    <plugins>
    ...
    <plugin>
    <groupId>com.spotify</groupId>
    <artifactId>docker-file-maven-plugin</artifactId>
    <version>1.4.3</version>
    <configuration>
        <repository>
             ${docker.image.prefix}/${project.artifactId}
        </repository>
        <buildArgs>
            <JAR_FILE>target/${project.build.finalName}.jar</JAR_FILE>
        </buildArgs>
    </configuration>
    </plugin>
    </plugin>
</build>
```
* <configuration> 블록 아래에는 도커 이미지 생성에 필요한 속성들을 설정한다.
* <repository> 요소에는 도커 리퍼지터리에 나타나는 도커 이미지의 이름을 지정한다. 
* 여기서 지정했듯이 이름의 제일 앞에는 docker.image.prefix 라는 이름의 메이븐 속성 값이 지정되고 그 다음에는 메이븐 프로젝트의 artifact ID가 붙는다. 
* 프로젝트의 artifact  ID는 바로 위의 artifactId 요소에 지정되어 있으며 docker.image.prefix 속성은 다음과 같이 properties 요소에 지정해야 한다. 
* <buildArgs> 요소 아래에는 메이븐 빌드가 생성되는 JAR 파일을 지정한다. (도커 이미지에 포함시키기 위해)
* 이때 target 디렉터리에 있는 JAR 파일의 이름을 결정하기 위해 메이븐 속성인 project.build.finalName 을 사용한다. 

```java
<properties>
...
<docker.image.prefix>tacocloud</docker.image.prefix>
</properties>

```
> 이것이 타코 클라우드 식자재 서비스의 pom.xml 파일이었다면 결과로 생성되는 도커 이미지는 도커 리퍼지터리의 tacocloud/ingredient-service에 저장되었을 것이다. 

#### 이처럼 메이븐 빌드 명세에 제공한 정보 외의 다른 모든 도커 이미지 정보는 Dockerfile이라는 이름의 파일에 정의된다. 
### 도커 이미지 docker 파일
```java
FROM openjdk:8-jdk-alpine
ENV SPRING_PROFILES_ACTIVE docker
VOLUMN /tmp
ARG JAR_FILE
COPY ${JAR_FILE} app.jar
ENTRYPOINT ["java", `
            "-Djava.security.egd=file:/dev/.urandom", `
            "-jar", `
            "/app.jar"]
```