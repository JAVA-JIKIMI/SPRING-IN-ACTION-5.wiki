# 19.1 배포 옵션
### 스프링 부트 애플리케이션은 다음 몇 가지 방법으로 빌드하고 실행할 수 있다.
* STS 나 IntelliJ IDEA 등의 IDE 에서 애플리케이션을 빌드하고 실행한다. 
* 메이븐 spring:run이나 그래들 bootRun 태스크를 사용하여 명령행에서 애플리케이션을 빌드하고 실행한다.
* 메이븐이나 그래들을 사용해서 실행 가능한 JAR 파일(명령행에서 실행되거나 클라우드에 배포될 수 있음)을 생성한다.   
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

* FROM에는 새 이미지의 기반이 되는 이미지를 지정한다. 새 이미지는 기본 이미지를 확장한다. 여기서는 기본 이미지가 OpenJDK 버전 8을 기반으로 하는 컨테이너 이미지인 openjdk:8-jdkalpine이다.
* ENV에는 환경 변수를 설정한다. 여기서는 활성 프로파일을 기반으로 스프링 부트 애플리케이션의 구성 속성을 변경할 것이므로 환경 변수인 SPRING_PROFILES_ACTIVE docker로 설정하였다. 
> 스프링 부트 애플리케이션이 docker 활성 프로파일로 시작하도록 하기 위해서다. 
* VOLUME은 컨테이너의 마운트 지점을 생성한다. 여기서는  필요 시에 컨테이너가 /tmp 디렉터리에 데이터를 쓸 수 있도록 /tmp에 마운트 지점을 생성한다. 
* ARG에는 빌드 시에 전달할 수 있는 인자를 선언한다. 여기서는 메이븐 플러그인의 <buildArgs> 블록에 지정된 인자와 동일한 JAR_FILE이라는 이름의 인자를 선언한다. 
* COPY는 지정된 경로의 파일을 다른 경로로 복사한다. 여기서는 메이븐 플러그인에 지정된 JAR 파일을 app.jar라는 이름의 파일로 도커 이미지에 복사한다. 
* ENTRYPOINT에는 컨테이너가 시작될 때 실행하기 위한 명령행 코드를 배열로 지정한다. 여기서는 실행 가능한 app.jar 파일을 실행시키지 위해 명령행에서 java를 사용하도록 지정한다. 

#### 일반적으로 스프링 부트 애플리케이션을 포함하는 컨테이너 이미지에는 SPRING_PROFILES_ACTIVE 환경 변수를 ENV에 설정하는 것이 좋다. 
> 이렇게 하면 도커에서 실행되는 애플리케이션에 고유한 빈과 구성 속성을 구성할 수 있기 때문이다.

### 식자재 서비스와 몽고 데이터 베이스에 연결
* 식자재 서비스의 경우는 별개의 컨테이너에서 실행되는 몽고 데이터 베이스에 우리 애플리케이션을 연결할 방법이 필요하다. 
* 기본적으로 스프링 데이터는 localhost의 27017 포트를 리스닝하는 몽고 데이터베이스와의 연결을 시도한다. 
* 그러나 이것은 로컬로 실행될 대만 가능하고 컨테이너일 때는 다르다. 따라서 spring.data.mongodb.host 속성을 구성하여 몽고 데이터베이스를 사용할 수 있는 호스트 이름을 스프링 데이터에 알려주어야 한다. 
* 다음의 도커에 특정된 구성을 application.yml 파일에 추가하여 docker 프로파일이 활성화될 때 스프링 데이터가 mongo라는 호스트의 몽고 데이터베이스를 연결하도록 구성할 수 있다. 
```java
spring:
   profiles: docker
   data: 
   mongodb:
      host: mongo
```
> 이렇게 하면 도커 컨테이너가 시작되는 즉시 mongo 호스트가 다른 컨테이너에서 실행 중인 몽고 데이터베이스로 연결된다. 이제는 도커 이미지를 빌드할 준비가 되었으므로 메이븐 래퍼를 사용해서 package와 dockerfile:build를 실행시켜 JAR 파일을 빌드하면 도커 이미지가 생성된다. 

```java
mvnw package dockerfile:build
```

* 식자재 서비스 컨테이너를 시작하기에 앞서 몽고 데이터베이스의 컨테이너를 먼저 시작해야한다. 
```java
$ docker run --name tacocloud-mongo -d  mongo:3.7.9-xenial
```

* 마지막으로 식자재 서비스 컨테이너를 실행하면 된다. 이때 방금 시작된 몽고 컨테이너와 연결한다. 
```java
$ docker run -p  8080:8081 \
             --link tacocloud-mongo:mongo
             tacocloud/ingredient-service
```
> 컨테이너의 스프링 부트 애플리케이션이 8081 포트로 실행되도록 구성했으므로 -p 매개변수에서는 내부 포트를 호스트의 8080 포트로 연결시킨다. 

> --link 매개변수는 이 컨테이너를 tacocloud-mongo 컨테이너와 연결시킨다. 그리고 이때 tacocloud-mongo 컨테이너의 호스트 이름을 mongo로 지정한다. 스프링 데이터가 이 호스트 이름을 사용해서 연결할 수 있도록 하기 위해서다. 

> 마지막으로 새 컨테이너에서 실행되는 이미지의 이름 (tacocloud/ingredient-service)을 지정한다. 
