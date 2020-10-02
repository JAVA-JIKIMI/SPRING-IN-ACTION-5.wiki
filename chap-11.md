### 11. 리액티브 API 개발하기
#### 스프링 WebFlux는 스프링 MVC의 대안이며 스프링  MVC와 동일한 개발 모델을 사용해어 리액티브 웹 애플리케이션을 작성할  수 있는 선택의 기회를 제공 
#### 스프링 5의 새로운 함수형 프로그래밍 방식을사용해서 리액티브 API를 생성 

#### 이 장에서 배우는 내용
* 스프링 WebFlux 사용하기
* 리액티브 컨트롤러와 클라이언트 작성하고 테스트하기
* REST API 소비하기
* 리액티브 웹 애플리케이션의 보안 

#### 리액티브 프로그래밍과 프로젝트 리액터의 핵심 내용을 10장에서 알아보았고 이런 기법을 스프링 애플리케이션에 적용
#### 6장에서 작성했던 컨트롤러에 스프링 5의 리액티브 프로그래밍 모델을 사용       
>  스프링 5의 새로운 리액티브 웹 프레임워크인 스프링 WebFlux 
* 스프링 WebFlux는 스프링 MVC와 매우 유사하며 적용하기 쉽다. 스프링 REST API 생성에 관해 우리가 이미 알고 있는 것의 많은 부분을 활용할 수 있다. 

### 11.1 스프링 WebFlux 사용하기   
* 매 연결마다 하나의 스레드를 사용하는 스프링 MVC 같은전형적인 서블릿 기반의 웹 프레임워크는 스레드 블로킹(차단)과 다중 스레드로 수행된다. 
* 따라서 블로킹 웹 프레임워크는 요청량의 증가에 따른 확장이 사실상 어렵다. 게다가 처리가 느린 작업 스레드로 인해 훨씬 더 심각한 상황이 발생한다. 
* 해당 작업 스레드가 풀로 반환되어 다른 요청 처리를 준비하는 데 더 많은 시간이 걸리기 때문이다. 상황에 따라서는 이 방식이 완벽히 받아들일 만하다. 
* 실제로 이것은 대부분의 웹 애플리케이션 개발에 10년 넘게 사용된 방법이다. 그러나 시대가 바뀌고 있다. 
 
### 비동기 웹 프레임워크
* 더 적은 수의 스레드(일반적으로 CPU 코어당 하나)로 더 높은 확장성을 성취한다. 
* 이벤트 루핑(event loop) 이라는 기법을 적용한 이런 프레임워크는 한 스레드당 많은 요청을 처리할 수 있어서 한 연결당 소요 비용이 더 경제적이다.  
* 비용이 드는 작업이 필요할 때 이벤트 루프는 해당 작업의 콜백(call back)을 등록하여 병행으로 수행되게 하고 다른 이벤트 처리로 넘어간다. 

#### 11.1.1 스프링 WebFlux 개요
* 스프링 5는 WebFlux라는 새로운 웹 프레임워크로 리액티브 웹 애플리케이션의 Flux는 스프링 MVC의 핵심 컴포넌트를 공유한다. 
* Spring MVC는 자바 서블릿 API의 상위 계층에 위치

#### WebFlux 특징
* Spring WebFlux 는 서블릿 API와 연계되지 않는다. 서블릿 API가 제공하는 것과 동일한 기능의 리액티브 버전인 리액티브 **HTTP API**의 상위 계층에 위치한다. 
* Spring WebFlux는 서블릿 API에 연결되지 않으므로 실행하기 위해 서블릿 컨테이너를 필요로 하지 않는다. 
* 대신에 블로킹이 없는 어떤 웹 컨테이너에서도 실행될 수 있으며 이에는 Netty, Undertow, 톰캣, Jetty 또는 다른 서블릿 3.1 이상의 컨테이너가 포함된다. 
* 함수형 프로그래밍 패러다임으로 컨트롤러를 정의하는 대안 프로그래밍 모델을 나타낸다. 

#### 11.1.2 리액티브 컨트롤러 작성하기
* 6장에서 타코 클라우드의 REST API 컨트롤러 생성을 리액티브를 변경
* 요청 처리 메서드를 가지고 있는 컨트롤러 - 도메인 타입(Taco, Order) 또는 도메인 타입의 컬렉션으로 입력과 출력을 처리  
* Iterable은 리액티브 타입이 아니며 Iterable에는 어떤 리액티브 오퍼레이션도 적용할 수 없음 
* 프레임워크가  Iterable 타입을 리액티브 타입으로 사용하여 여러 스레드에 걸쳐 작업을 분할하게 할 수도 없다. 
* recentTacos()가 Flux<Taco> 타입을 반환하게 하는 것이다. 

#### RxJava 타입 사용하기
* 스프링 WebFlux를 사용할 때 Flux나 Mono와 같은 리액티브 타입이 자연스러운 선택이지만 Observable이나 Single과 같은 RxJava 타입을 사용할 수 있다.
* WebFlux는 또한 Observable이나 리액터 Flux 타입의 대안으로 Flowable 타입을 반환할 수 있다.

#### 리액티브하게 입력 처리하기
* 지금까지는 컨트롤러 메서드가 반환하는 리액티브 타입
* 스프링 WebFlux를 사용할 때 요청을 처리하는 핸들러 메서드의 입력으로도 Mono나 Flux를 받을 수 있다.
* 리퍼지터리의 save() 메서드의 블로킹되는 호출이 끝나고 복귀되어야 postTaco()가 끝나고 복귀할 수 있다는 것을 의미한다. 요청은 두 번 블로킹된다. 
> postTaco()로 진입할 때와 postTaco()의 내부에서다. 
```java
@PostMapping(consumes = "application/json")
@ResponseStatus(HttpStatus.CREATED)
public Taco postTaco(@RequestBody Taco taco) {
    return tacoRepo.save(taco);
}
```

* 그러나 postTaco()에 조금만 리액티브 코드를 적용하면 완전하게 블로킹되지 않는 요청 처리 메서드로 만들 수 있다. 
* saveAll() 메서드는 Mono나 Flux를 포함해서 리액티브 스트림의 publisher 인터페이스를 구현한 어떤 타입도 인자로 받을 수 있다. 
* saveAll() 메서드는 Flux<Taco>를 반환한다.그러나 postTaco()의 인자로 전달된 Mono를 saveAll()에서  인자로 받았으므로 saveAll이 반환하는 Flux가 하나의 Taco객체만 포함되어야 한다.
* next()를 호출하여 Mono<Taco>로 받을 수 있으며 이것을 postTaco가 반환한다.
> (Flux는  0,1 또는 다수의(무한일 수 있는) 데이터를 갖는 파이프라인을 나타낸다. 반면에 Mono는 하나의 데이터 항목만 갖는  데이터셋에 최적화된 리액티브 타입)  

```java
@PostMapping(consumes = "application/json")
@ResponseStatus(HttpStatus.CREATED)
public Mono<Taco> postTaco(@RequestBody Mono<Taco> tacoMono) {
    return tacoRepo.saveAll(tacoMono).next();
}
```
 
### 11.2 함수형 요청 핸들러 정의하기
* 스프링 MVC 애노테이션 기반 프로그래밍 모델의 몇가지 단점
* 애노테이션 기반 프로그래밍이건 애노테이션이 무엇을 하는지와 어떻게 하는지를 정의하는 데 괴리가 있음
* 프로그래밍 모델을 커스터마이징 하거나 확장할 때 복잡해진다. 변경을 하려면 애노테이션 외부에 있는 코드로 작업  
* 디버깅 하기 어렵다. 애노테이션에 breakpoint를 설정할 수 없기 때문.

#### 스프링 5에는 리액티브 API를 정의하기 위한 새로운 함수형 프로그래밍 모델 소개
* 새로운 프로그래밍 모델은 프레임워크보다는 라이브러리 형태로 사용되므로 애노테이션을 사용하지 않고 요청을 핸들러 코드에 연관시킨다. 
* 스프링의 함수형 프로그래밍 모델을 사용한 API의 작성에는 다음 네가지 기본 타입이 수반된다.
* RequestPredicate: 처리될 요청의 종류를 선언한다. 
* RouterFunction: 일치하는 요청이 어떻게 핸들러에게 전달되어야 하는지를 선언한다. 
* ServerRequest: HTTP 요청을 나타내며 헤더와 몸체 정보를 사용할 수 있다.
* ServerResponse: HTTP 응답을 나타내며 헤더와 몸체 정보를 포함한다.  
> helper class를 static import: 함수형 타입을 생성하는데 사용 

```java

package tacos.web;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.reactive.function.server.RouterFunction;
import org.springframework.web.reactive.function.server.ServerRequest;
import org.springframework.web.reactive.function.server.ServerResponse;
import reactor.core.publisher.Mono;
import tacos.model.Taco;
import tacos.repository.TacoRepository;

import java.net.URI;

import static org.springframework.web.reactive.function.server.RequestPredicates.GET;
import static org.springframework.web.reactive.function.server.RequestPredicates.POST;
import static org.springframework.web.reactive.function.server.ServerResponse.ok;
import static reactor.core.publisher.Mono.just;
import static org.springframework.web.reactive.function.server.RouterFunctions.route;

@Configuration
public class RouterFunctionConfig {

    @Autowired
    private TacoRepository  tacoRepo;

    @Bean
    public RouterFunction<?> routerFunction() {
        return route(GET("/design/taco"), this::recents)
                .andRoute(POST("/design"), this::postTaco);
    }

    public Mono<ServerResponse> recents(ServerRequest  request) {
        return ServerResponse.ok().body(tacoRepo.findAll().take(12), Taco.class);
    }

    public Mono<ServerResponse> postTaco(ServerRequest request) {
        Mono<Taco> taco  = request.bodyToMono(Taco.class);
        Mono<Taco> savedTaco =  taco.flatMap(tacoRepo::save);
        return ServerResponse.created(URI.create("http://localhost:8080/design/taco" + savedTaco.map(Taco::getId))).body(savedTaco, Taco.class);
    }
}

// https://stackoverflow.com/questions/47179937/how-to-get-string-from-monostring-in-reactive-java
```

### Trouble shooting  

* Inferred type 'S' for type parameter 'S' is not within its bound; mono

[https://stackoverflow.com/questions/47918441/why-spring-reactivemongorepository-doest-have-save-method-for-mono]
[https://jira.spring.io/browse/DATACMNS-1385]

### 11.3 리액티브 컨트롤러 테스트하기
* 스프링 WebFlux를 사용하는 리액티브 컨트롤러의 테스트를 쉽게 작성하게 해주는 새로운 유틸리티

#### 11.3.1 GET 요청 테스트하기
* recentTacos() 메서드에 관해 /design/recent 경로의 HTTP GET 요청이 생기면 12개까지의 타코를 포함하는 JSON 페이로드가 응답에 포함되어야 한다. 
#### WebTestClient를 사용해서 DesignTacoControllerTest 테스트 하기  
* shouldReturnRecentTacos() 메서드는 Flux<Taco> 타입의 테스트 데이터 생성
* 모의(mock) TacoRepository의 findAll() 메서드의 반환 값으로 생성된 Flux 제공
* Flux가 발행하는 Taco 객체는 testTaco()라는 이름의 유틸리티 메서드에서 생성되며 이 메서드에서는 인자로 받은 숫자로 ID와 이름을 갖는 Taco 객체를 생성한다. 
* shouldReturnRecentTacos() 메서드에서는 모의 TacoRepository를 DesigTacoController의 생성자에 주입하여 이 클래스의 인스턴스를 생성한다.
* 그리고 이 인스턴스는 WebTestClient.bindToController()의 인자로 전달되어 WebTestClient 인스턴스가 생성된다.  
* 모든 테스트 준비가 완료되어 WebTestClient를 사용해서 /design/recent 의 GET 요청을 제출하고 기대하는 응답이 오는지 검사할 준비
* get().uri("/design/recent")의 호출은 제출(submit)요청을 나타내며 그 다음에 exchange()를 호출하면 해당 요청을 제출한다. 그리고 이 요청은 WebTestClient와 연결된 컨트롤러인 DesignTacoController에 의해 처리된다. 
* 마지막으로 요청 응답이 expectStatus()를 호출하여 응답이 HTTP 200(OK) 상태  코드를 갖는지 확인한다.
* jsonPath()를 여러  번 호출하여 응답 몸체의 JSON이 기대한 값을 갖는지  검사한다. 

####  11.3.2 POST 요청 테스트하기 
* 모든 종류의 HTTP 메서드를 테스트 하는 데도 사용할 수 있다. 
*  /design의 POST 요청을 제출하여 타코 클라우드 API의 타코 생성 엔드포인트를 테스트한다.  


```java

package tacos.web;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.when;

import java.util.ArrayList;
import java.util.List;

import org.junit.Test;
import org.mockito.Mockito;
import org.springframework.http.MediaType;
import org.springframework.test.web.reactive.server.WebTestClient;

import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;
import tacos.model.Ingredient;
import tacos.model.Ingredient.Type;
import tacos.model.Taco;
import tacos.repository.TacoRepository;

public class DesignTacoControllerTest {

    @Test
    public void shouldReturnRecentTacos() {
        Taco[] tacos = {
                testTaco(1L), testTaco(2L),
                testTaco(3L), testTaco(4L),
                testTaco(5L), testTaco(6L),
                testTaco(7L), testTaco(8L),
                testTaco(9L), testTaco(10L),
                testTaco(11L), testTaco(12L),
                testTaco(13L), testTaco(14L),
                testTaco(15L), testTaco(16L)};
        Flux<Taco> tacoFlux = Flux.just(tacos);

        TacoRepository tacoRepo = Mockito.mock(TacoRepository.class);
        when(tacoRepo.findAll()).thenReturn(tacoFlux);

        WebTestClient testClient = WebTestClient.bindToController(
                new DesignTacoController(tacoRepo))
                .build();

        testClient.get().uri("/design/recent")
                .exchange()
                .expectStatus().isOk()
                .expectBody()
                .jsonPath("$").isArray()
                .jsonPath("$").isNotEmpty()
                .jsonPath("$[0].id").isEqualTo(tacos[0].getId().toString())
                .jsonPath("$[0].name").isEqualTo("Taco 1")
                .jsonPath("$[1].id").isEqualTo(tacos[1].getId().toString())
                .jsonPath("$[1].name").isEqualTo("Taco 2")
                .jsonPath("$[11].id").isEqualTo(tacos[11].getId().toString())
                .jsonPath("$[11].name").isEqualTo("Taco 12")
                .jsonPath("$[12]").doesNotExist();
    }

    @Test
    public void shouldSaveATaco() {
        TacoRepository tacoRepo = Mockito.mock(
                TacoRepository.class);
        Mono<Taco> unsavedTacoMono = Mono.just(testTaco(null));
        Taco savedTaco = testTaco(null);
        Mono<Taco> savedTacoMono = Mono.just(savedTaco);

        when(tacoRepo.save(any())).thenReturn(savedTacoMono);

        WebTestClient testClient = WebTestClient.bindToController(
                new DesignTacoController(tacoRepo)).build();

        testClient.post()
                .uri("/design")
                .contentType(MediaType.APPLICATION_JSON)
                .body(unsavedTacoMono, Taco.class)
                .exchange()
                .expectStatus().isCreated()
                .expectBody(Taco.class)
                .isEqualTo(savedTaco);
    }


    private Taco testTaco(Long number) {
        Taco taco = new Taco();
        taco.setId(number != null ? number.toString(): "TESTID");
        taco.setName("Taco " + number);
        List<Ingredient> ingredients = new ArrayList<>();
        ingredients.add(
                new Ingredient("INGA", "Ingredient A", Type.WRAP));
        ingredients.add(
                new Ingredient("INGB", "Ingredient B", Type.PROTEIN));
        taco.setIngredients(ingredients);
        return taco;
    }
}
```


[참고]
* https://projectreactor.io/docs/core/release/api/reactor/core/publisher/Mono.html
* https://woowabros.github.io/experience/2019/03/18/tech-toby-reactive.html