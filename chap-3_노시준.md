
이 장에서는 데이터 퍼시스턴스(persistence)를 타코 클라우드 애플리케이션에 추가할 것이다. 이 때 상용구 코드(boilerplate code)를 없애기 위해 스프링의 JDBC 지원 기능을 사용하는 것부터 시작한다. 그다음에 더 많은 코드를 줄여서 JPA(Java Persistence API)로 데이터 리퍼지터리를 사용할 수 있도록 할 것이다.

상용구 코드(boilerplate code) : 언어의 문법이나 형식 등의 이유로 거의 수정 없이 여러 곳에 반복적으로 사용해야 하는 코드를 말하며, 이로 인해 작성할 코드의 분량만 많아진다

# 3.1 JDBC를 사용해서 데이터 읽고 쓰기

관계형 DB 사용시 고려할 수 있는 두 가지 방법은 JDBC와 JPA이다. 스프링의 JDBC 지원은 `JdbcTemplate` 클래스에 기반을 둔다. JdbcTemplate의 역할을 보기 위해 아래 예제를 참고하라.

```java
// JdbcTemplate 미사용

@Override
public Ingredient findById(String id){
	Connection connection = null;
	PreparedStatement statement = null;
	ResultSet resultSet = null;
	try {
		connection = dateSource.getConnection();
		statement = connection.prepareStatemet(
				"select id, name, type from Igredient where id = ?");
		statement.setString(1, id);
		resultSet = statement.executeQuery();
		Ingredient ingredient = null;
		if (resultSet.next()) {
			ingredient = new Ingredient(
				resultSet.getString("id"),
				resultSet.getString("name"),
				Ingredient.Type.valueOf(resultSet.getString("type")));
		}
		return ingredient;
	} catch (SQLException e) {
		// 여기서는 무엇을 해야할까?
	} finally {
		if (resultSet != null) {
			try { resultSet.close(); } catch (SQLException e) {}
		}
		if (statement != null) {
			try { statement.close(); } catch (SQLException e) {}
		}
		if (connection != null) {
			try { connection.close(); } catch (SQLException e) {}
		}
	}
	return null;
}
```

```java
// JdbcTemplate 사용

private JdbcTemplate jdbc;

@Override
public Ingredient findById(String id) {
	return jdbc.queryForObject(
			"select id, name, type from Ingredient where id=?",
			this::mapRowToIngredient, id);
}

private Ingredient mapRowToIngredient(Resultset rs, int rowNum)
			throws SQLException {
	return new Ingredient(
		rs.getString("id"),
		rs.getString("name"),
		Ingredient.Type.valueOf(rs.getString("type")));
}
```

위 두번째 코드는 간단하고, 명령문이나 데이터베이스 연결 객체를 생성하는 코드가 아예 없다. 그리고 메서드의 실행이 끝난 후 그런 객체들을 클린업하는 코드 또한 없다. 또한, catch 블록에서 올바르게 처리할 수 없는 예외를 처리하느 어떤 코드도 없다. 쿼리를 수행하고 그 결과를 Ingredient 객체로 생성하는 것에 초점을 두는 코드만 존재한다.

지금부터는 JDBC 퍼시스턴스를 우리 애플리케이션에 추가하는 데 필요한 첫 번째 단계를 알아본다. 우선, 도메인 객체를 수정하는 것부터 시작한다.

## 3.1.1 퍼시스턴스를 고려한 도메인 객체 수정하기

### Taco Class & Order Class

id 필드가 없으므로 추가한다. 더블어 타코가 언제 생성되었는지, 주문이 언제 되었는지 정보를 저장한다. 

### Taco

```java
...
import java.util.Date;

@Data
public class Taco {
	private Long id;
	private Date createdAt;
	...
}
```

### Order

```java
...
import java.util.Date;

@Data
public class Order {
	private Long id;
	private Date createdAt;
	...
}
```

## 3.1.2 JdbcTemplate 사용하기

JdbcTemplate를 사용하기위해 classpath에 추가해야 한다. pom.xml에 아래 코드 추가하면 된다.

H2는 데이터베이스의 일종으로 내장 데이터베이스이다.
```xml
<properties>
	<java.version>1.8</java.version>
	<h2.version>1.4.196</h2.version>
</properties>

<dependencies>
	...
		
	<dependency>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-jdbc</artifactId>
	</dependency>
		
	<dependency>
		<groupId>com.h2database</groupId>
		<artifactId>h2</artifactId>
		<scope>runtime</scope>
	</dependency>
	
</dependencies>
```

### JDBC 리퍼지터리 정의하기

식자재 repository는 다음 연산을 수행해야 한다.

- 데이터베이스의 모든 식자재 데이터를 쿼리하여 Ingredient 객체 컬렉션(여기서는 List)에 넣어야 한다.
- id를 사용해서 하나의 Ingredient를 쿼리해야 한다.
- Ingredient 객체를 데이터베이스에 저장해야 한다.

위 업무를 수행하기 위해 IngredientRepository 인터페이스를 아래와 같이 정의하였다.

### IngredientRepository.java

```java
package tacos.data;

import tacos.Ingredient;

public interface IngredientRepository {
	Iterable<Ingredient> findAll();
	Ingredient findById(String id);
	Ingredient save(Ingredient ingredient);
}
```

 

이제 실제로 사용하기 위해 위 코드를 구현해야 한다.

### JdbcIngredientRepository.java

```java
package tacos.data;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.core.RowMapper;
import org.springframework.stereotype.Repository;

@Repository
public class JdbcIngredientRepository {

	private JdbcTemplate jdbc;
	
	@Autowired
	public JdbcIngredientRepository(JdbcTemplate jdbc) {
		this.jdbc = jdbc;
	}
}
```

`@Repository` annotation은 `@Controller` 와 `@Component` 외에 스프링이 정의하는 몇 안 되는 스테레오타입 애노테이션 중 하나이며, 스프링 컴포넌트 검색에서 이 클래스를 자동으로 찾아서 스프링 애플리케이션 컨텍스트의 빈으로 생성해 준다.

스프링 MVC에서는 클래스의 역할을 구분하는 것이 중요하다. 스테레오타입 애노테이션은 스프링에서 주로 사용하는 역할 그룹을 나타내는 애노테이션이다. 예를 들어, `@Component`는 스프링이 자동으로 탐색하여 생성하는 빈으로 특정 클래스를 지정하는 클래스 수준의 애노테이션이며, `@Repository`는 `@Component`에서 특화된 데이터 엑세스 관련 애노테이션이다. `@Controller` 또한 `@Component`에서 특화된 애노테이션이며, 이것이 지정된 클래스가 스프링 웹 MVC 컨트롤러라는 것을 알려준다.

```java
...

@Repository
public class JdbcIngredientRepository implements IngredientRepository{

	...

	@Override
	public Iterable<Ingredient> findAll() {
		return jdbc.query(
				"select id, name, type from Ingredient",
				this::mapRowToIngredient);
	}

	@Override
	public Ingredient findById(String id) {
		return jdbc.queryForObject(
				"select id, name, type from Ingredient where id=?",
				this::mapRowToIngredient, id);
	}
	
	// rowMapper 작동방식 물어보기
	private Ingredient mapRowToIngredient(ResultSet rs, int rowNum)
			throws SQLException {
		return new Ingredient(
				rs.getString("id"),
				rs.getString("name"),
				Ingredient.Type.valueOf(rs.getString("type")));
	}

	@Override
	public Ingredient save(Ingredient ingredient) {
		jdbc.update(
				"insert into Ingredient (id, name, type) values (?, ?, ?)",
				ingredient.getId(),
				ingredient.getName(),
				ingredient.getType().toString());
		return ingredient;
	}
}
```

`findAll()`과 `findById()` 모두 유사한 방법으로 JdbcTemplate를 사용한다.

### findAll()

`query메서드`는 2개의 인자를 받는다. 첫번째는 `SQL`이며, 두 번째 인자는 스프링의 RowMapper 인터페이스를 우리가 구현한 `mapRowToIngredient 메서드`이다. 이 메서드는 쿼리 결과 세트 row 갯수만큼 호출되고 각각 객체로 생성하고 List에 저장한 후 반환한다.

### findById(String id)

세번째 인자가 SQL문의 '?'를 대신해서 삽입된다.

여기서 나온 `this::mapRowToIngredient` 는 `double colon operator`로 해당 메서드 `reference`를 전달한다. 자바 8에서 소개되었다. RowMapper 인터페이스의 mapRow() 메서드를 구현하는 방법을 사용할 수도 있다.

```java
@Override
public Ingredient findById(String id) {
	return jdbc.queryForObject(
		"select id, name, type from Ingredient where id=?",
		new RowMapper<Ingredient>() {
			public Ingredient mapRow(ResultSet rs, int rowNum)
				throws SQLException {
			return new Ingredient(
				rs.getString("id"),
				rs.getString("name"),
				Ingredient.Type.valueOf(rs.getString("type")));
			};
		}, id);
}
```

### 데이터 추가하기

```java
@Override
	public Ingredient save(Ingredient ingredient) {
		jdbc.update(
				"insert into Ingredient (id, name, type) values (?, ?, ?)",
				ingredient.getId(),
				ingredient.getName(),
				ingredient.getType().toString());
		return ingredient;
	}
```

### 컨트롤러에 리퍼지터리 주입하고 사용하기

완성된 코드를 DesignTacoController에 주입하고, Chapter 2에서 하드코딩으로 넣었던 Ingredient 객체의 List 대신, 데이터베이스로부터 읽은 데이터를 생성한 Ingredient 객체의 List를 제공할 수 있다.
```java
private final IngredientRepository ingredientRepo;
	
@Autowired
public DesignTacoController(IngredientRepository ingredientRepo) {
	this.ingredientRepo = ingredientRepo;
}
...
/*
List<Ingredient> ingredients = Arrays.asList(
      new Ingredient("FLTO", "Flour Tortilla", Type.WRAP),
      new Ingredient("COTO", "Corn Tortilla", Type.WRAP),
      new Ingredient("GRBF", "Ground Beef", Type.PROTEIN),
      new Ingredient("CARN", "Carnitas", Type.PROTEIN),
      new Ingredient("TMTO", "Diced Tomatoes", Type.VEGGIES),
      new Ingredient("LETC", "Lettuce", Type.VEGGIES),
      new Ingredient("CHED", "Cheddar", Type.CHEESE),
      new Ingredient("JACK", "Monterrey Jack", Type.CHEESE),
      new Ingredient("SLSA", "Salsa", Type.SAUCE),
      new Ingredient("SRCR", "Sour Cream", Type.SAUCE)
    );
*/
List<Ingredent> ingredients = new ArrayList<>();
ingredientRepo.findAll().forEach(i -> ingredients.add(i));
```


## 3.1.3 스키마 정의하고 데이터 추가하기

어플리케이션 구현을 위한 몇가지 테이블이 필요하다.

- Ingredient : 식자재 정보를 저장한다.
- Taco : 사용자가 식자재를 선택하여 생성한 타코 디자인에 관한 정보를 저장한다.
- Taco_ingredients: Taco와 Ingredient 테이블 간의 관계를 나타내며, Taco 테이블의 각 행에 대해 하나 이상의 행을 포함한다.
- Taco_Order : 주문 정보를 저장한다.
- Taco_Order_Tacos: Taco_Order와 Taco 테이블 간의 관계를 나타내며, Taco_Order 테이블의 각 행에 대해 하나 이상의 행을 포함한다

### 스프링을 활용한 스키마&데이터 세팅

스프링 부트는 `schema.sql`과 `data.sql`라는 파일이 `classpath`의 루트 경로에 있으면 애플리케이션이 실행될 때 데이터베이스에서 자동으로 실행한다.

## 3.1.4 타코와 주문 데이터 추가하기

`JdbcIngredientRepository`의 `save()` 메서드에서는 `JdbcTemplate`의 `update()` 메서드를 사용해서 Ingredient 객체를 데이터베이스 데이터로 저장한다.

간단한 예이며, 데이터를 저장할 때 더 많은 처리가 필요할 수 있다. JdbcTemplate을 사용해서 데이터를 저장하는 방법은 다음 두 가지가 있다.

- 직접 update() 메서드를 사용한다.
- SimpleJdbcInsert 래퍼 클래스를 사용한다.

### JdbcTemplate을 사용해서 데이터 저장하기

앞에서 다룬 `IngredientRepository`는 `Ingredient Table`만 다루기 때문에 비교적 쉬웠지만, `TacoRepository`와 `OrderRepository`는 `Taco_Ingredients table` 과 `Taco_Order_Tacos table`을 각각 업데이트해주어야 하기에 조금 더 복잡하다.

```java
package tacos.data;

import java.sql.Timestamp;
import java.sql.Types;
import java.util.Arrays;
import java.util.Date;

import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.core.PreparedStatementCreator;
import org.springframework.jdbc.core.PreparedStatementCreatorFactory;
import org.springframework.jdbc.support.GeneratedKeyHolder;
import org.springframework.jdbc.support.KeyHolder;
import org.springframework.stereotype.Repository;

import tacos.Ingredient;
import tacos.Taco;

@Repository
public class JdbcTacoRepository implements TacoRepository{

	private JdbcTemplate jdbc;
	
	public JdbcTacoRepository(JdbcTemplate jdbc) {
		this.jdbc = jdbc;
	}
	
	@Override
	public Taco save(Taco taco) {
		long tacoId = saveTacoInfo(taco);
		taco.setId(tacoId);
		for (Ingredient ingredient : taco.getIngredients()) {
			saveIngredientToTaco(ingredient, tacoId);
		}
		return taco;
	}
	
	private long saveTacoInfo(Taco taco) {
		taco.setCreatedAt(new Date());
		PreparedStatementCreator psc =
				new PreparedStatementCreatorFactory(
					"insert into Taco (name, createdAt) values (?, ?)",
					Types.VARCHAR, Types.TIMESTAMP
				).newPreparedStatementCreator(
					Arrays.asList(
							taco.getName(),
							new Timestamp(taco.getCreatedAt().getTime())));
		
		KeyHolder keyHolder = new GeneratedKeyHolder();
		jdbc.update(psc, keyHolder);
		
		return keyHolder.getKey().longValue();
	}
	
	private void saveIngredientToTaco(
			Ingredient ingredient, long tacoId) {
		jdbc.update(
				"insert into Taco_Ingredients (taco, ingredient) " +
				"values (?, ?)",
				tacoId, ingredient.getId());
	}

}
```

### 위 코드에서의 특징

- PreparedStatementCreator를 사용하여 saveTacoInfo 메서드를 구현함
- keyHolder를 활용하여 타코 ID를 반환함
- 해당 taco ID를 통해 Taco_ingredient 를 업데이트 함

구현된 JdbcTacoRepository를 사용하기 위해 DesignTacoController View에 주입하는 작업을 진행한다.

```java
package tacos.web;

...

@Slf4j
@Controller
@RequestMapping("/design")
@SessionAttributes("order")
public class DesignTacoController {
	
	private final IngredientRepository ingredientRepo;
	
	private TacoRepository tacoRepo;
	
	@Autowired
	public DesignTacoController(IngredientRepository ingredientRepo, TacoRepository tacoRepo) {
		this.ingredientRepo = ingredientRepo;
		this.tacoRepo = tacoRepo;
	}

		...
	  
	  @ModelAttribute(name = "order")
	  public Order order() {
		  return new Order();
	  }

	  @ModelAttribute(name = "taco")
	  public Taco taco() {
		  return new Taco();
	  }
	  

	  @PostMapping
	  public String processDesign(
			  @Valid Taco design,
			  Errors errors, @ModelAttribute Order order) {
		  if (errors.hasErrors()) {
			  return "design";
		  }

		  Taco saved = tacoRepo.save(design);
		  order.addDesign(saved);
		  return "redirect:/orders/current";
	  }

}
```

### 위 코드의 특징

- `DesignTacoController`는 `IngredientRepository`와 `TacoRepository` 2개를 인자로 받는다.
- `@ModelAttribute` 애노테이션으로 `Order`와 `Taco` 객체가 `Model`에 추가되게 해준다.
- `Order`는 다수의 HTTP 요청에 걸쳐 존재하기에 클래스 수준의 `@SessionAttributes` 에노테이션을 지정하여 세션에서 계속 보존되도록 한다.
- `processDesign 메서드`가 실제로 저장하는 업무를 수행한다

### SimpleJdbcInsert를 사용해서 데이터 추가하기

JdbcTacoRepository는 KeyHolder와 PreparedStatementCreator를 사용했다. 주문을 저장할 때도 타코의 경우와 유사하다. 대신 복잡한 PreparedStatementCreator 대신 SImpleJdbcInsert를 사용하는 방법을 보여줄 것이다. SimpleJdbcInsert는 데이터를 더 쉽게 테이블에 추가하기 위해 JdbcTemplate을 래핑한 객체다.

```java
package tacos.data;

...

@Repository
public class JdbcOrderRepository implements OrderRepository {

	private SimpleJdbcInsert orderInserter;
	private SimpleJdbcInsert orderTacoInserter;
	private ObjectMapper objectMapper;

	@Autowired
	public JdbcOrderRepository(JdbcTemplate jdbc) {
		this.orderInserter = new SimpleJdbcInsert(jdbc)
				.withTableName("Taco_Order")
				.usingGeneratedKeyColumns("id");

		this.orderTacoInserter = new SimpleJdbcInsert(jdbc)
				.withTableName("Taco_Order_Tacos");

		this.objectMapper = new ObjectMapper();
	}

	@Override
	public Order save(Order order) {
		order.setPlacedAt(new Date());
		long orderId = saveOrderDetails(order);
		order.setId(orderId);
		List<Taco> tacos = order.getTacos();

		for (Taco taco : tacos) {
			saveTacoToOrder(taco, orderId);
		}

		return order;
	}

	private long saveOrderDetails(Order order) {
		@SuppressWarnings("unchecked")
		Map<String, Object> values =
		objectMapper.convertValue(order, Map.class);
		values.put("placedAt", order.getPlacedAt());

		long orderId =
				orderInserter
				.executeAndReturnKey(values)
				.longValue();
		return orderId;
	}

	private void saveTacoToOrder(Taco taco, long orderId) {
		Map<String, Object> values = new HashMap<>();
		values.put("tacoOrder", orderId);
		values.put("taco", taco.getId());
		orderTacoInserter.execute(values);
	}

}
```


Taco_Order와 Taco_Order_Tacos 테이블에 데이터를 추가하기 위해 두 개의 SimpleJdbcInsert 인스턴스를 생성한다.

SimpleJdbcInsert는 데이터를 추가하는 두 개의 유용한 메서드인 execute()와 executeAndReturnkey()를 갖고 있다. 두 메서드는 모두 Map<String, Object>를 인자로 받는다. 이 Map의 키는 column 이름과 대응되며, Map의 값을 값에 대응한다.

Order 객체의 속성 값들을 Map의 항목으로 복사하면 되므로 이런 Map의 생성은 쉽다. 그러나 Order 객체는 여러 개의 속성을 가지기에 한번에 처리하기 위해 `ObjectMapper`와 이것의 convertValue()를 사용한다. 이렇게 되면 values의 placedAt 속성 값이 Order의 placedAt 값을 가진다.

### OrderController 업데이트 하기

```java
package tacos.web;

import javax.validation.Valid;

import org.springframework.validation.Errors;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.SessionAttributes;
import org.springframework.web.bind.support.SessionStatus;

import lombok.extern.slf4j.Slf4j;
import tacos.Order;
import tacos.data.OrderRepository;

@Slf4j
@Controller
@RequestMapping("/orders")
@SessionAttributes("order")
public class OrderController {

	private OrderRepository orderRepo;

	public OrderController(OrderRepository orderRepo) {
		this.orderRepo = orderRepo;
	}

	@GetMapping("/current")
	public String orderForm() {
		return "orderForm";
	}

	@PostMapping
	public String processOrder(@Valid Order order, 
			Errors errors, SessionStatus sessionStatus) {
		if (errors.hasErrors()) {
			return "orderForm";
		}

		orderRepo.save(order);
		sessionStatus.setComplete();

		return "redirect:/";
	}

}
```

OrderRepository를 주입하였다. processOrder는 주문이 완료되고 데이터베이스에 주문 객체가 저장되기 때문에 더이상 해당 정보를 session에 저장할 필요가 없다. 따라서, sessionStatus.setComplete를 통해 세션을 재설정한다.

### Converter 클래스 만들기

데이터의 타입을 변환해 주는 컨버터 클래스를 작성하자. 이 클래스는 스프링의 Converter 인터페이스에 정의된 convert() 메서드를 구현한다.

```java
package tacos.web;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.core.convert.converter.Converter;
import org.springframework.stereotype.Component;

import tacos.Ingredient;
import tacos.data.IngredientRepository;

@Component
public class IngredientByIdConverter implements Converter<String, Ingredient>{
	private IngredientRepository ingredientRepo;
	
	@Autowired
	public IngredientByIdConverter(IngredientRepository ingredientRepo) {
		this.ingredientRepo = ingredientRepo;
	}
	
	@Override
	public Ingredient convert(String id) {
		return ingredientRepo.findById(id);
	}
}
```

Converter<String, Ingredient>에서 String은 변환할 값의 타입이고, Ingredient는 변환된 값의 타입이다.


# 3.2 스프링 데이터 JPA를 사용해서 데이터 저장하고 사용하기

### 많이 알려진 스프링 데이터 프로젝트들

- 스프링 데이터 JPA
- 스프링 데이터 MongoDB
- 스프링 데이터 Neo4
- 스프링 데이터 레디스
- 스프링 데이터 카산드라

스프링 데이터가 작동하는 방법을 알기 위해 이번 장 앞에서 작성한 JDBC 기반의 리퍼지터리를 스프링 데이터 JPA로 교체하는 것부터 시작할 것이다. 그러나 우선, 스프링 데이터 JPA를 프로젝트 빌드 파일에 추가해야 한다.

## 3.2.1 스프링 데이터 JPA를 프로젝트에 추가하기

스프링 데이터 JPA는 JPA 스타터를 통해서 스프링 부트 애플리케이션에서 사용할 수 있다. 아래와 같이 의존성 추가 필요.

```xml
<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```

## 3.2.2 도메인 객체에 애노테이션 추가하기

우선 JPA 매핑 애노테이션을 우리 도메인 객체에 추가해야 한다. 아래 코드를 참고해서 Ingredient, Taco, Order 클래스를 열고 해당 애노테이션을 추가할 것이다.

```java
@Data
@RequiredArgsConstructor
@NoArgsConstructor(access=AccessLevel.PRIVATE, force = true)
@Entity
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

Ingredient를 JPA entity로 선언하려면 반드시 `@Entity` 애노테이션을 추가해야 한다. 그리고 이것의 id 속성에는 반드시 `@Id`를 지정하여 이 속성이 데이터베이스의 개체를 고유하게 식별한다는 것을 나타내야 한다.

JPA에서는 개체가 인자 없는(noarguments) 생성자를 가져야 한다. 따라서 lombok의 `@NoArgsConstructor`를 지정해 주었다. 하지만, 인자 없는 생성자의 사용을 원치 않으므로 access 속성을 `AccessLevel.PRIVATE`으로 설정하여 클래스 외부에서 사용하지 못하게 했다. 그리고 Ingredient에는 초기화가 필요한 final 속성들이 있으므로 force 속성을 true로 설정하였다. 이에 따라 Lombok이 자동 생성한 생성자에서 그 속성들을 null로 설정한다.

```java
// Taco Class
@Data
@Entity
public class Taco {
	
	@Id
	@GeneratedValue(strategy = GenerationType.AUTO)
	private Long id;
	
	private Date createdAt;
	
	@NotNull
	@Size(min=5, message="Name must be at least 5 characters long")
	private String name;
	
	@ManyToMany(targetEntity = Ingredient.class)
	@Size(min=1, message="You must choose at least 1 ingredient")
	private List<Ingredient> ingredients;
	
	@PrePersist
	void createdAt() {
		this.createdAt = new Date();
	}
}
```

`@Id` 애노테이션이 사용되었고, 데이터베이스가 자동으로 생성해 주는 ID 값이 사용될 수 있도록 @GeneratedValue 애노테이션의 strategy 속성 값이 GenerationType.AUTO 로 설정되었다.

Taco 및 이것과 연관되 Ingredient들 간의 관계를 선언하기 위해 ingredients 속성에는 `@ManyToMany` 애노테이션이 지정되었다. 하나의 Taco 객체는 많은 Ingredient 객체를 가질 수 있기 때문이다.

`@PrePersist` 애노테이션이 지정되어 있는 새로운 메서드인 `createdAt()`은 Taco 객체가 저장되기 전에 createdAt 속성을 현재 일자와 시간으로 설정하는 데 사용될 것이다.

```java
package tacos;

...

@Data
@Entity
@Table(name = "Taco_Order")
public class Order implements Serializable{
	
	private static final long serialVersionUID = 1L;
	@Id
	@GeneratedValue(strategy = GenerationType.AUTO)
	private Long id;
	
	private Date placedAt;
	...

	@ManyToMany(targetEntity = Taco.class)
	private List<Taco> tacos = new ArrayList<>();
	
	public void addDesign(Taco design) {
		this.tacos.add(design);
	}
	
	@PrePersist
	void placedAt() {
		this.placedAt = new Date();
	}
}
```

Taco class와 유사하다. 차이점은 `@Table` 애노테이션이다.

`@Table` 애노테이션은 어떤 개체에도 사용될 수 있지만, `Order`의 경우는 반드시 필요하다. 만일 이 애노테이션을 지정하지 않으면 JPA가 Order라는 이름의 테이블로 Order 개체를 저장할 것이다. 그러나 Order는 SQL의 예약어이므로 문제가 생기기 때문에 `@Table` 애노테이션이 필요하다. 도메인 객체의 JPA 애노테이션 추가가 제대로 되었으므로 이제는 리퍼지터리를 작성할 것이다.

## 3.2.3 JPA 리퍼지터리 선언하기

JDBC 버전의 리퍼지터리에서는 리퍼지터리가 제공하는 메서드를 우리가 명시적으로 선언하엿다. 그러나 스프링 데이터에서는 그 대신 CurdRepository 인터페이스를 확장할 수 있다.

```java
package tacos.data;

import org.springframework.data.repository.CrudRepository;

import tacos.Ingredient;

public interface IngredientRepository 
		extends CrudRepository<Ingredient, String>{
	// Iterable<Ingredient> findAll();
	// Ingredient findById(String id);
	// Ingredient save(Ingredient ingredient);

}
```

CrudRepository 인터페이스에는 데이터베이스의 CRUD 연산을 위한 많은 메서드가 선언되어 있다. CrudRepository는 매개변수화 타입이다. 첫 번째 매개변수는 리퍼지터리에 저장되는 개체 타입이며, 두 번째 매개변수는 개체 ID 속성의 타입이다. IngredientRepository의 경우는 매개변수 타입이 Ingredient와 String이어야 한다.

위와 동일하게 TacoRepository와 OrderRepository도 변경해야 한다.

CrudRepository 인터페이스를 확장한 3개의 인터페이스를 선언하였다. 이를 구현하는 클래스를 작성해야 한다고 생각할 수 있으나 스프링 데이터 JPA가 각 인터페이스 구현체인 클래스를 자동으로 생성해 주기 때문에 따로 생성할 필요가 없다.

### 부트스트랩 클래스 변경

```java
@SpringBootApplication
public class TacoCloudApplication {

	public static void main(String[] args) {
		SpringApplication.run(TacoCloudApplication.class, args);
	}
	@Bean
	public CommandLineRunner dataLoader(IngredientRepository repo) {
		return new CommandLineRunner() {
			@Override
			public void run(String... args) throws Exception {
				repo.save(new Ingredient("FLTO", "Flour Tortilla", Type.WRAP));
				repo.save(new Ingredient("COTO", "Corn Tortilla", Type.WRAP));
				repo.save(new Ingredient("GRBF", "Ground Beef", Type.PROTEIN));
				repo.save(new Ingredient("CARN", "Carnitas", Type.PROTEIN));
				repo.save(new Ingredient("TMTO", "Diced Tomatoes", Type.VEGGIES));
				repo.save(new Ingredient("LETC", "Lettuce", Type.VEGGIES));
				repo.save(new Ingredient("CHED", "Cheddar", Type.CHEESE));
				repo.save(new Ingredient("JACK", "Monterrey Jack", Type.CHEESE));
				repo.save(new Ingredient("SLSA", "Salsa", Type.SAUCE));
				repo.save(new Ingredient("SRCR", "Sour Cream", Type.SAUCE));
			}
		};
	}
}
```

애플리케이션이 시작되면서 호출되는 dataLoader() 메서드에서 식자재 데이터를 데이터베이스에 미리 저장할 필요가 있기 때문에 위와 같이 코드 수정을 진행하였다. JDBC에서는 data.sql에서 진행하였다.

### 컨버터 변경하기

```java
package tacos.web;

import java.util.Optional;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.core.convert.converter.Converter;
import org.springframework.stereotype.Component;

import tacos.Ingredient;
import tacos.data.IngredientRepository;

@Component
public class IngredientByIdConverter implements Converter<String, Ingredient>{
	private IngredientRepository ingredientRepo;

	@Autowired
	public IngredientByIdConverter(IngredientRepository ingredientRepo) {
		this.ingredientRepo = ingredientRepo;
	}

	@Override
	public Ingredient convert(String id) {
		Optional<Ingredient> optionalIngredient = ingredientRepo.findById(id);
		return optionalIngredient.isPresent() ?
				optionalIngredient.get() : null;
	}
}
```

String 타입의 식자재 ID를 사용해서 데이터베이스에 저장된 특정 식자재 데이터를 읽은 후 Ingredient 객체로 변환하기 위해 컨버터를 사용한다.

JDBC 기반에서는 IngredientRepository 인터페이스를 구현하는 리퍼지터리 클래스인 JdbcIngredientRepository의 findById() 메서드가 실행되었다. 그러나 스프링 데이터 JPA에서는 자동으로 구현된 findById() 메서드가 실행되고 데이터베이스에서 식자재를 찾지 못했을 때 null이 반환될 수 있으므로 안전한 처리를 위해 위와 같이 변경한 것이다.

## 3.2.4 JPA 리퍼지터리 커스터마이징하기

특정 ZIP 코드로 배달된 모든 주문 데이터도 데이터베이스로부터 가져와야 한다고 했을 때 아래와 같이 OrderRepository에 메서드를 선언하면 쉽게 해결된다.

```java
public interface OrderRepository extends CrudRepository<Order, Long>{
	List<Order> findByDeliveryZip(String deliveryZip);
}

```

리퍼지터리 구현체를 생성할 때 스프링 데이터는 메서드 이름을 분석한다. findByDeliveryZip 같은 경우 deliveryZip 속성과 일치하는 모든 개체를 찾아야 한다는 것을 스프링 데이터가 알 수 있다.

한가지 예를 더 들면 아래와 같이 메서드 추가 시, DeliveryZip 속성과 일치하고 PlacedAt이 startDate와 endDate 사이에 있는 것을 반환하게 된다

```java
public interface OrderRepository extends CrudRepository<Order, Long>{
	List<Order> readOrdersByDeliveryZipAndPlacedAtBetween(
		String deliveryZip, Date startDate, Date endDate);
}

```

쿼리가 복잡한 경우는 메서드 이름만 가지고는 표현하기 힘들다. 그럴경우 아래와 같이 `@Query` 애노테이션을 추가할 수 있다.

```java
@Query("Order o where o.deliveryCity='Seattle'")
List<Order> readOrderDeliveredInSeattle();
```

## 요약

- 스프링의 JdbcTemplate은 JDBC 작업을 굉장히 쉽게 해준다.
- 데이터베이스가 생성해 주는 ID의 값을 알아야 할 때는 PreparedStatementCreator와 KeyHolder를 함께 사용할 수 있다.
- 데이터 추가를 쉽게 실행할 때는 SimpleJdbcInsert를 사용하자.
- 스프링 데이터 JPA는 리퍼지터리 인터페이스를 작성하듯이 JPA 퍼시스턴스를 쉽게 해준다.