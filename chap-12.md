이전에는 스프링 WebFlux를 사용해서 리액티브하고 블로킹이 없는 컨트롤러를 생성하는 방법을 알아보았다. 

그러나 같이 작동되는 다른 컴포넌트도 블로킹이 없어야 진정한 블로킹 없는 컨트롤러가 될 수 있다. 

만일 블로킹 되는 리퍼지터리에 의존하는 스프링 WebFlux 리액티브 컨트롤러를 작성한다면, 이 컨트롤러는 해당 리퍼지터리의 데이터 생성을 기다리느라 블로킹될 것이다. 

따라서 컨트롤러로부터 데이터베이스에 이르기까지 데이터의 전체 flow가 리액티브하고 블로킹되지 않는 것이 중요하다. 

## 스프링 데이터의 리액티브 개념 이해하기

스프링 데이터는 **Kay 릴리즈 트레인**부터 Reactvie Repository의 지원을 제공하기 시작했다.

Reactvie Repository는 카산드라, 몽고DB, 카우치베이스, Redis 등을 지원한다. 

하지만 RDB나 JPA는 지원하지 않는데, 이들은 표준화된 비동기 API를 제공하지 않기 때문이다.

따라서 앞으로 카산드라와 몽고DB를 이용하여 스프링 데이터 리액티브를 사용해볼 것이다.
***
**스프링 데이터 리액티브 개요**

Reactvie Repository는 도메인 타입이나 컬렉션 대신, Mono나 Flux를 인자로 받거나 반환하는 메서드를 갖는다.
***
**리액티브와 리액티브가 아닌 타입 간의 변환**

기존에 RDB를 사용중일 때도 Reactive Programming을 애플리케이션에 적용할 수 있다.

RDB가 블로킹 없는 Reactive Query를 지원하지 않더라도, 우선 블로킹 되는 방식으로 데이터를 가져와서 가능한 빨리 리액티브 타입으로 변환하여 상위 컴포넌트들이 Reactive의 장점을 활용하게 할 수 있다. 

예를 들어, RDB와 스프링 데이터 JPA를 사용한다고 해보자. 이 경우 OrderRepository는 다음과 같은 시그니처의 메서드를 가질 수 있다.
```java
List<Order> findByUser(User user);
```
이 findByUser()는 블로킹 방식으로 동작한다. 왜냐하면 List가 Reactive 타입이 아니므로 어떤 Reactive 오퍼레이션도 수행할 수 없기 때문이다. 

게다가 컨트롤러가 findByUser()를 호출했다면 결과를 리액티브하게 사용할 수 없어 확장성을 향상시킬 수 없다.

이 경우엔 가능한 빨리 Reactive가 아닌 List를 Flux로 변환하여 결과를 처리한다.
```java
List<Order> orders = repo.findByUser(someUser);
Flux<Order> orderFlux = Flux.fromIterable(orders);
```
Mono를 사용할 경우엔 아래와 같이 작성하면 된다.
```java
Order order = repo.findById(id);
Mono<Order> orderFlux = Mono.just(order);
```
이처럼 Mono의 just()나 Flux의 fromIterable(), fromArray(), fromStream()을 사용하면 Repository의 Reactive가 아닌 블로킹 코드를 격리시키고 애플리케이션의 어디서든 
Reactive 타입으로 처리하게 할 수 있다.

이번엔 저장하는 경우에 대해서 살펴보자. Mono나 Flux 모두 자신들이 발행하는 데이터를 도메인 타입이나 Iterable 타입으로 추출하는 오퍼레이션을 가지고 있다.
```java
Taco taco = tacoMono.block();
tacoRepo.save(taco);

Iterable<Taco> tacos = tacoFlux.toIterable();
tacoRepo.saveAll(tacos);
```
Mono의 block()이나 Flux의 toIterable()은 추출 작업을 할 때 블로킹이 된다. 따라서 이런식의 Mono와 Flux를 사용을 최소화 해야 한다.
***
블로킹되는 타입을 더 Reactive하게 추출 할 수도 있다. Mono나 Flux를 구독하면서 발행되는 요소 각각에 대해 원하는 오퍼레이션을 수행하는 것이다.
```java
tacoFlux.subscribe(
        taco -> {
            tacoRepo.save(taco);
        }
);
```
tacoRepo의 save는 여전히 블로킹 오퍼레이션이다. 

그러나 Flux나 Mono가 발행하는 데이터를 소비하고 처리하는 Reactive 방식의 subscribe()를 사용하므로 블로킹 방식의 일괄처리보다는 더 바람직하다.

## 리액티브 몽고DB 리퍼지터리 작성하기

NoSql 중 하나인 몽고DB는 문서형 DB다. 몽고DB는 BSON(Binary JSON) 형식의 문서로 데이터를 저장하며, 다른 DB에서 데이터를 쿼리하는 것과 거의 유사한 방법으로 문서를 
쿼리하거나 검색할 수 있다. 

몽고DB를 스프링 데이터로 사용하는 방법은 JPA를 스프링 데이터로 사용하는 방법과 크게 다르지 않다. 

즉, 도메인 타입을 문서 구조로 매핑하는 애노테이션을 도메인 클래스에 지정한다. 

그리고 JPA와 동일한 프로그래밍 모델을 따르는 Repository Interface를 작성하면 된다.
***
**스프링 데이터 몽고DB 활성화하기**
리액티브 스프링 데이터 몽고DB 스타터 의존성을 추가하자.
```xml
<dependency>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-data-mongodb-reactive</artifactId>
</dependency>
```
이렇게 빌드에 의존성을 추가하면 스프링 데이터 리액티브 몽고DB 지원을 활성화하는 자동-구성이 수행된다. (Repository Interface 자동 구현) 

스프링 데이터 몽고DB는 기본적으로 27017 포트를 리스닝한다. 

그러나 테스트와 개발에 편리하도록 in-memory 내장 몽고DB를 사용할 수도 있다. 아래와 같이 Flapdoodle 의존성을 빌드에 추가한다.
```xml
<dependency>
   <groupId>de.flapdoodle.embed</groupId>
   <artifactId>de.flapdoodle.embed.mongo</artifactId>
</dependency>
```
***
**도메인 타입을 문서로 매핑하기**
스프링 데이터 몽고DB는 몽고DB에 저장되는 문서 구조로 도메인 타입을 매핑하는 데 유용한 애노테이션들을 제공한다. 

그 중 아래 3개가 가장 많이 사용된다.
```
@Id : 지정된 속성을 문서 ID로 지정한다. Serializable 타입인 어떤 속성에도 지정할 수 있다.

@Document : 지정된 도메인 타입을 몽고DB에 저장되는 문서로 선언한다.

@Field : 몽고DB의 문서에 속성을 저장하기 위해 필드 이름(과 선택적으로 순서)을 지정한다. 
@Field가 지정되지 않은 도메인 타입의 속성들은 필드 이름과 속성 이름을 같은 것으로 간주된다.
```
이 애노테이션들을 이용하여 Ingredient 클래스를 작성한다.
```java
package tacos;

import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.mapping.Document;

import lombok.AccessLevel;
import lombok.Data;
import lombok.NoArgsConstructor;
import lombok.RequiredArgsConstructor;

@Data
@RequiredArgsConstructor
@NoArgsConstructor(access=AccessLevel.PRIVATE, force=true)
@Document
public class Ingredient {
  
  @Id
  private final String id;
  private final String name;
  private final Type type;
  
  public static enum Type {
    WRAP, PROTEIN, VEGGIES, CHEESE, SAUCE
  }

}
```