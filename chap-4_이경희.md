Enabling Spring security

# 4.1 스프링 시큐리티 활성화하기

1. 스프링 부트 보안 스타터 의존성을 빌드 명세에 추가

```java
<dependency>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

2. HTTP 기본 인증 대화 상자 제공

#### Username 필드에 user를 입력한다. Password는 무작위로 자동 생성된다. 
#### 36자리의 비밀번호를 password 필드에 붙여넣기하고 로그인 한다. 

- 애플리케이션을 사용할 수 있는 권한이 부여되어 우리가 접속한 페이지가 나타난다.

#### security starter build dependency 추가시 기본 보안 구성 
- 모든 요청 경로는 인증 되어야한다.
- 어떤 특정 역할이나 권한이 없다.
- 로그인 페이지가 따로 없다.
- 스프링 시큐리티의 HTTP 기본 인증(로그인 폼)을 사용해서 인증된다.
- 사용자는 하나만 있으며 이름은 user다. 비밀번호는 암호화해준다. (잘못된 비밀번호를 입력했을 경우 알아서 에러 메세지를 반환 해준다.)

[기능 요구사항 분석]

* 타코 클라우드 애플리케이션의 보안을 제대로 구축 하려면 더 많은 작업이 필요하다. 
- 최소한 다음 기능을 할수 있도록 스프링 시큐리티를 구성해야 한다.

- [x] [시나리오 생각해보기]
- 스프링 시큐리티의 HTTP 인증 대화상자 대신 우리의 로그인 페이지로 인증한다.
- 다수의 사용자를 제공하며 새로운 타코 클라우드 고객이 사용자로 등록할 수 있는 페이지가 있어야 한다.
- 서로 다른 HTTP 요청 경로마다 서로 다른 보안 규칙을 적용
- 홈페이지와 사용자 등록  페이지는 인증이 필요하지 않다.
- 타코 클라우 드의 이런 보안 요구를 충족하기 위해서는 스프링 자동-구성이 하는 것을 대체하기 위한 작업을 해야 한다.
- 한명 이상의 사용자를 가질 수 있도록 타코 클라우드에 적합한 사용자 스토어를 구성하는 것부터 시작한다.

# 4.2 스프링 시큐리티 구성하기

스프링 시큐리티의 기본 구성 클래스 작성하기 

```java
package tacos.security;

import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.authentication.builders.AuthenticationManagerBuilder;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;

@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {

    @Override
    public void configure(HttpSecurity httpSecurity) throws Exception {
        httpSecurity
                .authorizeRequests()
                .antMatchers("/design", "/orders")
                .access("hasRole('ROLE_USER')")
                .antMatchers("/", "/**").access("permitAll")
                .and()
                .httpBasic();
    }

    @Override
    public void configure(AuthenticationManagerBuilder authenticationManagerBuilder) throws Exception {
        authenticationManagerBuilder.inMemoryAuthentication()
                                    .withUser("user1")
                                    .password("{noop}password1")
                                    .authorities("ROLE_USER")
                                    .and()
                                    .withUser("user2")
                                    .password("{noop}password2")
                                    .authorities("ROLE_USER");
    }

//    @Bean
//    PasswordEncoder passwordEncoder() {
//        return new BCryptPasswordEncoder();
//    }

}

```

[질문] SecurityConfig 클래스는 무엇을 하는걸까?

- 사용자의 HTTP 요청 경로에 대해 접근 제한과 같은 보안 관련 처리를 우리가 원하는 대로 할 수 있게 해준다.
- http://localhost:8080으로 접속하기 테스트
- 홈페이지가 바로 나타난다.
- SecurityConfig 클래스의 configure() 메서드에서 모든 사용자의 홈페이지 접근을 허용했기 때문이다.
- HTTP 기본 인증 대화상자 대신 다른 HTTP 로그인 대화상자를 보게 될 것이다.

타코 클라우드 애플리케이션의 로그인 페이지를 생성하고 보안을 구성하기에 앞서 먼저 알아 둘 것이 있다.

- 한 명 이상의 사용자를 처리할 수 있도록 사용자  정보를  유지/관리하는 사용자 스토어를 구성하는 것이다.
- 스프링 시큐리티에서는 여러 가지의 사용자 스토어 구성 방법을 제공한다.
- 인메모리 사용자 스토어
- JDBC 기반 사용자 스토어
- 커스텀 사용자 명세 서비스
- SecurityConfig 클래스는 보안 구성 클래스인 WebSecurityConfigurerAdapter의 서브 클래스다. 그리고 두개의 configure() 메서드를 오버라이딩 하고 있다.
- configure(HttpSecurity)는 HTTP 보안을 구성하는 메서드다.
- configure(AuthenticationManagerBuilder)는 사용자 인증 정보를 구성하는 메서드이며 위의 사용자 스토어 중 어떤 것을 선택하든 이 메서드에 구성한다.
- configure() 메서드에는  인증을 하기 위해  사용자를 찾는 방법을 지정
- 인자로 전달된 AuthenticationManagerBuilder를 사용한다.

## 4.2.1. 인메모리 사용자 스토어에 사용자 정의하기
    - 테스트 목적이나 간단한 애플리케이션에는 편리
    - 사용자 정보의 추가나 변경이 쉽지 않다.
    - 사용자의 추가, 삭제, 변경을 해야  한다면 보안 구성 코드를 변경한 후 애플리케이션을 다시 빌드하고 배포, 설치

```java
public void configure(AuthenticationManagerBuilder authenticationManagerBuilder) throws Exception {
    authenticationManagerBuilder.inMemoryAuthentication()
                                .withUser("user1")
                                .password("{noop}password1")
		                .authorities("ROLE_USER") // 사용자 권한 부여 
                                .and()
                                .withUser("user2")
                                .password("{noop}password2")
                                .authorities("ROLE_USER");
}
```

- AuthenticationManagerBuilder는 인증 명세를 구성하기 위해 빌더 형태의 API를 사용한다.
- 이때는 inmemoryAuthentication() 메서드를 사용하여 보안 구성 자체에 사용자 정보를 직접 지정할 수 있다.
- withUser()를호출하면 해당 사용자의 구성이 시작되며 이때 사용자 이름을인자로 전달한다.
- 비밀번호와 부여 권한은 각각 password()와 authorities() 메서드의 인자로 전달하여 호출한다. (.authories("ROLE_USER") 대신 .role("USER")를 사용해도 된다.
- and() 메서드를 통해 연속해서 withUser()를 호출하여 여러 사용자를 지정할 수 있다.

> 스프링 5부터는 반드시 비밀번호를 암호화해야 하므로 만일 password()메서드를 호출하여 암호화하지 않으면 접근 거부(HTTP 443) 또는 Internal Server  Error(HTTP 500)가 발생된다.

## 4.2.2 JDBC 기반의 사용자 스토어

- 사용자 정보는 관계형 데이터 베이스로 유지/관리되는 경우가 많으므로 JDBC 기반의 사용자 스토어가 적합해 보인다.

```java
import javax.sql.DataSource;

@Autowired
DataSource dataSource;

@Override
public void configure(AuthenticationManagerBuilder authenticationManagerBuilder) throws Exception {
    authenticationManagerBuilder.jdbcAuthentication()
                                .dataSource(dataSource);
}
```

- configure() 에서는 AuthenticationManagerBuilder의 jdbcAuthentication()을 호출
- 이때 데이터 베이스를 액세스 하는 방법을 알 수 있도록 dataSource()메서드를 호출하여 DataSource도 설정해야 한다.
- @Autowired 애노테이션을 지정했으므로 DataSource가 자동으로 주입된다.

# 스프링 시큐리티의 기본 사용자 쿼리를 대체하기

- 스프링 시큐리티의 사용자 정보 데이터 베이스 스키마를 사용할 때는 방금 전에 작성한 configure() 메서드의 코드면 충분하다.
- 사용자 정보를 저장하는 테이블과 열이 정해져 있고 쿼리가 미리 생성되어 있기 때문이다.
- 사용자 정보를 찾을 때 스프링 시큐리티의 내부 코드에서는 기본적으로 다음 쿼리를 수행한다.

```java
public static final String DEF_USER_BY_USERNAME_QUERY = "select username, password, enabled " + "from users " +
"where username = ?";

public static final String DEF_AUTHORITIES_BY_USERNAME_QUEYR = "select username, authority " + "from authorities " +
"where username = ?";

public static final String DEF_GROUP_AUTHORITIES_BY_USERNAME_QUERY = "select g.id, g.group_name, ga_authority " + 
"from authorites g, group_members gm, group_authorities ga " + 
"where gm.username = ? " + 
"and g.id = ga.group_id " +
"and g.id = gm.group_id ";
```

- 사용자 정보는 users 테이블에 권한은 authorities 테이블에 내부적으로 기본 생성이된다.
- 그룹의 사용자는 group_members 테이블에, 그룹의 권한은 group_authorities 테이블에 있다.

```java
@Override
public void configure(AuthenticationManagerBuilder authenticationManagerBuilder) throws Exception {
    authenticationManagerBuilder.jdbcAuthentication()
                                .dataSource(dataSource);
                                .usersByUsernameQuery("select username, password, enabled from users " 
				+ "where username=?")
				.authoritiesByUsernameQuery("select username, authority from authorities " + "where username=?");																 
                                .passwordEncoder(new BCryptPasswordEncoder());
}
```

- 이 쿼리에서 사용하는 테이블의 이름은 스프링 시큐리티의 기본 데이터베이스 테이블과 달라도 된다. (여기서는 기본 데이터 베이스 테이블을 사용)
- usersByUsernameQuery()와 authoritiesByUsernameQuery() 메서드를 사용하여 사용자 정보와 권한 쿼리만을 대체
- groupAuthoritiesByUsername()을 호출하여 그룹 권한 쿼리도 대체하여 사용할 수 있다.

# 암호화된 비밀번호 사용하기

- 인증 쿼리에서는 사용자 비밀번호는 데이터 베이스에 저장된다.
- 평문으로 저장하지 않고 비밀번호를  암호화해서 저장
- 사용자가 입력한 평문과 비밀번호가 일치하지 않기 때문에 인증에 실패
- 비밀번호를 데이터 베이스에 저장할 때와  사용자가  입력한 비밀번호는 모두 같은 암호화 알고리즘을 사용해서  암호화 해야한다.
- 비밀번호를 암호화 할 때는 다음과 같이  passwordEncoder() 메서드를 호출하여 비밀번호 인코더를 지정

# 암호화 알고리즘 
- BCryptPasswordEncoder : bcrypt 를 해싱 암호화
- NoOpPasswordEncoder: 암호화하지 않는다.
- Pbkdf2PasswordEncoder: PBKDF2를 암호화한다.
- SCryptPasswordEncoder: scrypt를 해싱 암호화한다.
- StandardPasswordEncoder: SHA-256을 해싱 암호화한다.


```java
// Taco 프로젝트에서는 BCryptPasswordEncoder 사용 PasswordEncoder 인터페이스 정의
public interface PasswordEncoder {
	String encode(CharSequence rawPassword);
  boolean matches(CharSequence rawPassword, String encodedPassword);   // 저장된 비밀번호와 비교  
}
```

- 어떤 비밀번호 인코더를 사용하든 일단 암호화되어 데이터 베이스에 저장된 비밀번호는 해독되지 않는다.

4.2.3 LDAP 기반 사용자 스토어 

LDAP 이란 무엇인가요?

LDAP(Lightweight Directory Access Protocol)

```java
@Override
public void configure(AuthenticationManagerBuilder authenticationManagerBuilder) throws Exception {
    authenticationManagerBuilder.ldapAuthentication()
                                .userSearchBase("ou=people")
                                .userSearchFilter("(uid={0}")
                                .groupSearchBase("ou=groups")
                                .groupSearchFilter("member={0}")
                                .passwordCompare()
                                .passwordEncoder(new BCryptPasswordEncoder())
                                .passwordAttribute("userPasscode");
}
```
* userSearchBase() 메서드는 사용자를 찾기 위한 기준점 쿼리를 제공
* groupSearchBase()에는 그룹을 찾기 위한 기준점 쿼리를 지정


4.2.4 사용자 인증의 커스터 마이징 

사용자 데이터도 앞 챕터의 내용과 같은 방법으로 퍼시스턴스를 처리한다.

- JDBC기반 인증을 사용할 수 있다.

- 사용자 정보를 저장하는 도메인 객체와 리퍼지터리 인터페이스를 생성한다.

# 사용자 도메인 객체와 퍼시스턴스 정의하기

- 애플리케이션을 사용해서 타코 클라우드 고객이 등록할 때는 사용자 이름과 비밀번호 외에 전체 이름, 주소, 전화번호도 제공해야 한다.
- 이 정보는 주문 폼에 미리 보여주기 위해 사용되지만 이외의 다양한 목적으로도 사용될 수 있다.

```java
사용자 개체(entity) 정의하기
@Entity
@Data
@NoArgsConstructor(access=AccessLevel.PRIVATE, force=true)
@RequiredArgsConstructor
public class User implements UserDetails {
   private static final long serialVersionUID = 1L;

@Id
@GeneratedValue(strategy=GerenationType.AUTO)
private Long id;

private final String username;
private final String password;
private final String fullname;
private final String street;
private final String city;
private final String state;
private final String zip;
private final String phoneNumber;

@Override
public Collection<? extends GrantedAutority> getAuthorities() {
    return Arrays.asList(new SimpleGrantedAuthority("ROLE_USER"));
}

@Override
public boolean isAccountNonExpired() {
    return true;
}

@Override
public boolean isAccountedNonLocked() {
    return true;
}

@Override
public boolean isCredentialsNonExpired() {
   return true;
}

@Override
public boolean isEnabled() {
   return true;
}
 
}

```

* 3장에서 정의했던 다른 도메인 클래스보다 User 클래스는 더 많은 정보를 포함한다. 
* 몇가지 속성 정의와 더불어 User 클래스는 스프링 시큐리티의 UserDetails 인터페이스를 구현한다. 
* userDetails를 구현한 User 클래스는 기본 사용자 정보를 프레임 워크에 제공한다. 
> 예를 들어 해당 사용자에게 부여된 권한과 해당 사용자 계정을 사용할 수 있는지의 여부 등이다. (권한과 접속 계정 상태)  
* getAuthorities() 메서드는 해당 사용자에게 부여된 권한을 저장한 컬렉션을 반환한다. 
* 메서드 이름이 is로 시작하고 Expired로 끝나는 다양한 메서드들은 해당 사용자 계정의 활성화 또는 비활성화 여부를 나타내는 boolean 값을 반환한다. 
> 일단 지금은 타코 클라우드에서 사용자를 비활성화할 필요가 없으므로 메서드 이름이 is로 시작하고 Expired로 끝나는 메서드들은 모두 true(사용자가 활성화됨을 나타냄)를 반환한다. 

> User가 정의되었으므로 이제는 다음과 같이 리퍼지터리 인터페이스를 정의할 수 있다. 
* 사용자 이름, id로 User를 찾기 위해 사용자 명세 서비스에서 사용 
```java
package tacos.data;
import org.springframework.data.repository.CrudRepository;
import tacos.User;

public interface UserRepository extends CrudRepository<User, Long> {
    User findByUsername(String username);
}

```

# 사용자 명세 서비스 생성하기

- 스프링 시큐리티의 UserDetailsService는 다음과 같이 간단한 인터페이스다.

```java
public interface UserDetailsService {
	UserDetails loadUserByUsername (String username)
	            throws UsernameNotFoundException;
}
```

- 이 인터페이스를 구현하는 클래스의 메서드에는 사용자 이름이 인자로 전달되며 메서드 실행 후 UserDetails 객체가 반환된다. 
- 해당 사용자 이름이 없으면 UsernameNotFoundException을 발생시킨다.
- User 클래스에서는 UserDetails를 구현하고 UserRepository에서는 findByUsername() 메서드를 제공하므로, 우리의 UserDetailsService 구현 클래스에서 사용해야 하는 모든 것이 준비 완료

* 커스텀 사용자 명세 서비스 정의하기

```java
public class UserRepositoryUserDetailsService implemnents UserDetailsService {
	private UserRepository userRepo;

@Autowired 
public UserRepositoryUserDetailsService(UserRepository userRepo) {
   this.userRepo = userRepoo;
}

@Override
public UserDetails loadUserByUsername(Stribng username) throws UsernameNotFoundException {
   User user = userRepo.findByUsername(username);

   if(user != null) {
      return user;
   }
   throw new UsernameNotFoundException(
       "User '"+ username + "' not found");
}

}
```


> UserRepositoryUserDetailsService 에서는 생성자를 통해서 UserRepository의 인스턴스가 주입된다. 

> 그 다음 loadUserByUsername() 메서드에서는 주입된 UserRepository인스턴스의 findByUsername()을 호출하여 User를 찾는다. 

> UserRepositoryUserDetailsService 클래스에는 @Service 애노테이션이 지정되어 있다. 스프링 스테레오타입 애노테이션 중 하나이며 스프링이 검색을 해준다는 것을 나타낸다.

> 따라서 이 클래스를 빈으로 선언하지 않아도 된다. 스프링이 자동으로 이 클래스를 찾아 빈으로 생성하기 때문이다. 

* 그러나 우리의 [커스텀 명세 서비스를 스프링 시큐리티에 구성]하는 것을 여전히 해야 한다. 
1. SecurityConfig 클래스의 configure() 메서드에 다음과 같이 추가하면 된다. 

```java
public class SecurityConfig extends WebSecurityConfigurerAdapter {
...

@Autowired 
private UserDetailsService userDetailsService;

@Override 
protected void configure(AuthenticationManagerBuilder authentication) throws Exception {
   authentication.userDetailsService(userDetailsService);
}


```
* SecurityConfig로 자동 주입된 UserDetailsService 인스턴스를 인자로 전달하여 UserDetailsService() 메서드를 호출한다. 

2. JDBC 기반 인증에서 했던 것 처럼 비밀번호가 암호화되어 데이터베이스에 저장될 수 있도록 비밀번호 인코더를 구성해야 한다.
* 이때는 우선 PasswordEncoder 타입의 빈을 선언한다. 
* PasswordEncoder()를 호출하여 이 빈을 우리의 사용자 명세 서비스에 구성 config에 주입하게 하면 된다. 


```java
public class SecurityConfig extends WebSecurityConfigurerAdapter {
...

@Autowired 
private UserDetailsService userDetailsService;

@Bean 
public PasswordEncoder encoder() {
    return new BCryptPasswordEncoder();
}

@Override 
protected void configure(AuthenticationManagerBuilder authentication) throws Exception {
   authentication
   .userDetailsService(userDetailsService)
   .passwordEncoder(encoder());
}

```

* 여기서 configure() 메서드의 제일 마지막 코드에 주목
* 단순히 encoder() 메서드를 호출한 후 반환값을 passwordEncoder()의 인자로 전달하는 것처럼 보인다. 
* 실제로는 encoder()에 @Bean 애노테이션이 지정되었으므로 encoder() 메서드가 생성한 BCryptPasswordEncoder 인스턴스가 스프링 애플리케이션 컨텍스트에 등록, 관리되며 이 인스턴스가 애플리케이션 컨텍스트로부터 주입되어 반환된다. 이렇게 함으로써 우리가 원하는 종류의 PasswordEncoder 인스턴스가 스프링 애플리케이션 컨텍스트에 등록, 관리되며 이 인스턴스가 애플리케이션 컨텍스트로부터 주입되어 반환된다. 이렇게 함으로써 우리가 원하는 종류의 PasswordEncoder 빈 객체를 스프링의 관리하에 사용할 수 있다(클래스와 클래스 인스턴스 생성 및 주입의 전 과정을 스프링이 관리하는 @Component 애노테이션과는 의미가 다르다).

> 다음 JPA 리퍼지토리에서 사용자 정보를 읽는 커스텀 사용자 명세 서비스를 갖게 되었으므로 데이터베이스에 사용자 정보를 저장하는 방법이 필요
1. 사용자 등록 페이지 생성
* 스프링 시큐리티에서는 보안의 많은 관점을 알아서 처리해 준다. 그러나 사용자 등록 절차에는 직접 개입하지 않는다.
* 이를 처리하기 위한 스프링 MVC 코드를 작성
* RegistrationController 클래스에서는 등록 폼을 보여주고 처리한다.

> 사용자 등록 컨트롤러 
```java
@Controller // 이 클래스가 컨트롤러임을 나타내고 컴포넌트 자동 검색이 되어야 한다
@RequestMapping("/register")
public class RegistrationController {
   private UserRepository userRepo;
   private PasswordEncoder passwordEncoder;

   public RegistrationController(UserRepository userRepo, PasswordEncoder passwordEncoder) {
     this.userRepo = userRepo;
     this.passwordEncoder = passwordEncoder;
   }

   @GetMapping 
   public String registerForm() {
      return "registration";
   }

   @PostMapping
   public String proccessRegistration(RegistrationForm form) {
      userRepo.save(form.toUser(passwordEncoder));
      return "redirect:/login";
   }
}

```
* /register의 GET요청이 registerForm() 메서드에 의해 처리된다. 이 메서드에서는 논리 뷰 이름이 registration만 반환한다. 
* 반환된 뷰(registration)를 정의하는 Thymeleaf 템플릿을 보여준다. 
* proccessRegistration() 메서드에서 HTTP POST 요청이 처리된다. 이때 이 메서드의 인자로 전달된 RegistrationForm 객체가 요청 데이터와 바인딩 된다. 


```java


@Data
public class RegistrationForm {

   private String username;
   private String password; 
   private String fullname;
   private String street;
   private String city;
   private String state;
   private String zip;
   private String phone;

   public User toUser(PasswordEncoder passwordEncoder) {
      return new User(
        username, passwordEncoder.encode(password), fullname, street, city, state, zip, phone);   
   }
}

```

* RegistrationForm은 유용한 속성들을 정의하는 코드
* 클래스 생성자와 속성들의 게터 세터는 컴파일시 롬복에서 자동으로 생성해준다. 
* toUser() 메서드는 RegistrationForm의 속성 값을 갖는 새로운 User 객체를 생성한다. 
> 이 객체는 processRegistration() 메서드에서 UserRepository를 사용하여 저장된다. 

* RegistrationController에는 PasswordEncoder가 주입된다는 것을 이미 알고 있다. 이것은 SecurityConfig 클래스에 추가했던 PasswordEnCoder빈과 똑같은 것이다. 
* 폼 제출이 처리될 때 RegistrationController는 PasswordEncoder 객체(여기서는 BCryptPasswordEncoder)를 toUser()는 PasswordEncoder 객체를 사용해서 암호화한다. 
* 비밀번호가 데이터베이스에 저장되기 전에 toUser()는 PasswordEncoder 객체를 사용해서 암호화한다. 
* 제출된 비밀번호는 이런 방법으로 암호화된 형태로 저장되며 향후에 사용자 명세 서비스가 이 비밀번호를 사용해서 사용자를 인증한다. 
> 타코 클라우드 애플리케이션의 사용자 등록과 인증 지원이 완성되었다. 

# 기본적으로 모든 웹 요청은 인증이 필요하기 때문에 이 문제를 해결하기 위해 지금부터는 웹 요청의 보안을 처리하는 방법을 알아야 한다.

4.3 웹 요청 보안 처리하기 

```java 
@Override 
protected void configure(HttpSecurity http) throws Exception {
...
}
```

* configure() 메서드는 HttpSecurity 객체를 인자로 받는다. 
* HttpSecurity 객체는 웹 수준에서 보안을 처리하는 방법을 구성하는데 사용된다. HttpSecurity를 사용해서 구성할 수 있는 것은 다음과 같다.
> HTTP 요청 처리를 허용하기 전에 충족되어야 할 특정 보안 조건을 구성한다. 

> 커스텀 로그인 페이지를  구성한다. 

> 사용자가 애플리케이션의 로그아웃을 할 수 있도록 한다. 

> CSRF 공격으로부터 보호하도록 구성한다. 

## 해당 요청 시에 사용자가 합당한 권한을 갖는지 확인하는 것이 HttpSecurity 구성에서 가장 많이 하는 것 중 하나다. 

* 타코 클라우드 고객이 이런 보안 요구사항들을 충족하는지 확인하는 방법

4.3.1 웹 요청 보안 처리하기
- [x] [시나리오 생각해보기] 
[step 1]
* 웹 요청 처리를 위한 절차를 생각해본다. 이런 규칙을 지정할 때에는 순서가 중요하다.
1. 요청 API /design과 /orders에 대해 인증된 사용자에게만 허용되어야 한다. 
2. 이외의 모든 다른 요청은 모든 사용자에게 허용되어야 한다. 
3. configure() 메서드 에서 요구사항을 정확하게 처리해 준다. 
 
[step 2]
* configure 메서드의 요구사항 및 조건
1. antMatchers() 순서를 바꾸면 모든 요청의 사용자에게 permitAll()이 적용되므로 /design과 /orders의 요청은 효력이 없어진다. 
2. hasRole()과 permitAll은 요청 경로의 보안 요구를 선언하는 메서드다. 
3. configure 메서드에 필요한 보안 규칙을 추가한다. 
4. 애플리케이션의 인증 요구사항은 간단하게 access()와 SpEL 표현식을 사용하여 해결한다. 

# 사용 가능한 모든 메서드를 보여준다. 
요청 경로가 보안 처리되는 방법을 정의하는 구성 메서드와 그 메서드가 하는일에 대해서 알아보자.

# 4.11 스프링 표현식을 사용해서 인증 규칙 정의하기
```java 
@Override 
protected void configure(HttpSecurity http) throws Exception { 
    http 
    .authorizeRequests()
    .antMatchers("design", "orders")
    .access("hasRole('ROLE_USER')")
    .antMatcher("/", "/**").access("PermitAll");
}
```


```java 
@Override 
protected void configure(HttpSecurity http) throws Exception {
     http
     .authorizeRequests()   // ExpressiontInterceptUrlRegistry 객체를 반환 
                            // ExpressionUrlAuthorizationConfigurer<HttpSecurity>.ExpressionInterceptUrlRegistry
     .antMatchers("/design", "/orders")
     .hasRole("ROLE_USER")
     .antMatcher("/", "/**").permitAll();
}

```
#### [표 4.1 *요청 경로가 보안 처리되는 방법을 정의하는 구성 메서드* ]
메서드 | 하는일 | 
----- | ----- |
access(String) | 인자로 전달된 SpEL(Spring Expression Language. 표현식이 true면 접근을 허용한다. | 
anonymous() | *익명의 사용자에게 접근을 허용한다.* |
authenticated() | 익명이 아닌 사용자로 인증된 경우 접근을 허용한다. |
denyAll() | 무조건 접근을 거부한다. |
fullyAuthenticated() | 익명이 아니거나 또는 remember-me(바로 아래 참조)가 아닌 사용자로 인증되면 접근을 허용한다. | 
hasAnyAuthority(String...) | 지정된 권한 중 어떤 것이라도 사용자가 갖고 있으면 접근을 허용한다. |
hasAnyRole(String...) | 지정된 역할 중 어느 하나라도 사용자가 갖고 있으면 접근을 허용한다. | 
hasAuthority(String) | 지정된 권한을 사용자가 갖고 있으면 접근을 허용한다. | 
hasIpAddress(String) | 지정된 IP주소로부터 요청이 오면 접근을 허용한다. | 
hasRole(String) | 지정된 역할을 사용자가 갖고 있으면 접근을 허용한다. | 
not() | 다른 접근 메서드들의 효력을 무효화한다. |
permitAll() |  무조건 접근을 허용한다. |
rememberMe() | remember-me(이전 로그인 정보나 쿠키나 데이터베이스로 저장한 후 일정 기간 내에 다시 접근 시 저장된 정보로 자동 로그인됨)를 통해 인증된 사용자의 접근을 허용한다. |

> 요청 처리의 기본적인 보안 규칙을 제공한다. 그러나 각 메서드에 정의된 보안 규칙만 사용된다는 제약이 있다. 

> 이의 대안으로 access() 메서드를 사용하면 더 풍부한 보안 규칙을 선언하기 위해 SpEL  

#### [표 4.2 *스프링 시큐리티에서 확장된 SpEL*]
메서드 | 하는일 | 
----- | ----- |
authentication | 해당 사용자의 인증 객체 |
denyAll | 항상 false를 산출한다. | 
hasAnyRole(역할 내역) | 지정된 역할 중 어느 하나라도 해당 사용자가 갖고 있으면 true | 
hasRole(역할) | 지정된 역할을 해당 사용자가 갖고 있으면 true | 
hasIpAddress(IP 주소) | 지정된 IP주소로부터 해당 요청이 온 것이면 true | 
isAnonymous()  | 해당 사용자가 익명 사용자이면 true | 
isAuthenticated()  | 해당 사용자가 익명이 아닌 사용자로 인증되었으면 true |
isFullyAuthenticated() | 해당 사용자가 익명이 아니거나 또는 remember-me가 아닌 사용자로 인증되었으면 true 
isRememberMe() | 해당 사용자가 remember-me 기능으로 인증되었으면 true | 
permitAll | 항상 true를 산출한다. | 
principal | 해당 사용자의 principal 객체 | 

 
## 4.3.2 커스텀 로그인 페이지 생성하기
* 타코 애플리케이션 로그인 페이지 작성
- [x] [시나리오 생각해보기]
1. 스프링 시큐리티에서 제공하는 HTTP 기본 로그인 폼을 커스텀 로그인 페이지로 변경한다. 
2. 기본 로그인 페이지를 교체하기 위해 커스텀 로그인 페이지가 있는 경로를 스프링 시큐리티에 알려주어야 함.
3. and() 호출을 추가하여 인증 구성 코드와 연결시킨다. 추가적인 새 HTTP 구성을 적용할 준비가 되었다는 것을 나타낸다. 
4. configure(HttpSecurity) 메서드의 인자로 전달되는 HttpSecurity 객체의 formLogin() 호출하여 변경된 로그인 페이지를 알려준다. 
5. formLogin()은 커스텀 로그인 폼을 구성하기 위해 호출한다. 
6. loginPage()에는 커스텀 로그인 페이지의 경로를 지정한다. 
7. 사용자가 인증되지 않아 로그인이 필요하다고 스프링 시큐리티가 판단할 때 해당 경로를 연결해준다. 
8. 해당 경로의 요청을 처리하는 컨트롤러를 제공해야 한다. 
9. WebConfig에 뷰 컨트롤러로 선언
10. addViewControllers() 메서드에서는 로그인 페이지의 뷰 컨트롤러를 설정
11. '/' 경로를 홈페이지 컨트롤러에 연관시키는 뷰 컨트롤러도 지정되어 있다. 

```java
protected void configure(HttpSecurity http)  throws Exception  {
   http
   .authorzeRequests()
   .antMatchers("/design", "/orders")
   .access("hasRole('ROLE_USER')")
   .antMatchers("/", "/**").access("permitAll")
   .and()
   .formLogin()
   .loginPage("/login");
}
```


#### 리스트 4.13 WebConfig에 뷰 컨트롤러 선언하기  
 
```java
@Override
public void addViewControllers(ViewControllerRegistry registry) {
   registry.addViewController("/").setViewName("home");
   registry.addViewController("/login");
}
```

[로그인 페이지 작성과 요청 시나리오 생각해보기]
- [x] 로그인 페이지 작성 후 서버로 전달해야 할 파라미터와 요청 절차에 대해 생각해본다.  
1. 요청 페이지에서 로그인 아이디와 패스워드 입력한다. 
2. 입력한 아이디와 패스워드를 form submit 하며 http method는 POST로 요청을 보낸다. 
3. 이때 로그인 버튼을 누름과 동시에 클릭 이벤트가 발생되고 /login 경로를 통해 서버로 전달한다. 
4. 스프링 시큐리티는 /authenticate 경로의 요청으로 로그인을 처리한다. 


```java
.and()
.formLogin()
.loginPage("/login")
.loginProccessingUrl("/authenticate")
.usernameParameter("user")
.passwordParameter("pwd")

```

5. 로그인하면 해당 사용자의 로그인이 필요하다고 스프링 시큐리티가 판단했을 당시에 사용자가 머물던 페이지로 바로 이동한다. 
6. 사용자가 직접 로그인 페이지로 이동했을 경우는 로그인한 후 루트 경로(메인 페이지 등)로 이동한다.

```java
.and()
.formLogin()
.loginPage("/login")
.defaultSuccessUrl("/design")
```

## 4.3.3. 로그아웃 하기 
- [x] [로그아웃 시나리오 생각해보기]
1. HttpSecurity 객체의 logout을 호출해야 한다. 
```java
.and()
.logout()
.logoutSuccessUrl("/")
```
2. /logout의 POST 요청을 가로채는 보안 필터를 설정한다. 
3. 로그아웃 기능을 제공하기위해 뷰에 로그아웃 폼과 버튼을 추가해야한다.  
4. 로그아웃 버튼을 클릭하면 세션이 종료되고 애플리케이션에서 로그아웃 된다. 
5. 로그아웃 이후 다시 로그인 페이지로 이동시키거나 알림을 주거나 다른 페이지 경로로 이동이 가능하게 할 수 있다. (logoutSuccessUrl) 

## 4.3.4 CSRF 공격 방어하기
- [x] [시나리오 생각해보기]
* Cross-Site Request Forgery(크로스 사이트 요청 위조) 보안 공격에 대한 대비와 방어 코드의 구현이 필요하다고 생각해보자.
* 사용자가 웹사이트에 로그인한 상태에서 악의적인 코드(사이트 간의 요청을 위조하여 공격)가 삽입된 페이지를 열면 공격 대상이 된다. 
* 웹사이트에 자동으로 폼이 제출되고 이 사이트는 위조된 공격 명령이 믿을 수 있는 사용자로부터 제출된 것으로 판단하게 되어 공격에 노출된다.   

1. 폼의 숨김 필드에 넣을 CSRF 토큰을 생성
2. 해당 필드에 토큰을 넣은 후 나중에 서버에서 사용한다. 
3. 이후 해당 폼이 제출될 때는 폼의 다른 데이터와 함께 토큰도 서버로 전송된다. 
4. 서버에서는 이 토큰을 원래 생성 되었던 토큰과 비교하며 토큰이 일치하면 해당 요청의 처리가 허용된다. 
5. 일치하지 않는다면 해당 폼이 토큰이 있다는 사실을 모르는 악의적인 웹사이트에서 제출된 것으로 간주

##  시큐리티에서 내장된 CSRF 방어 기능
* 기본으로 활성화되어 있어서 우리가 별도로 구성할 필요가 없다. 
* 단지 CSRF 토큰을 넣을 _csrf라는 이름의 필드를 애플리케이션이 제출하는 폼에 포함시키면 된다. 
* _csrf 라는 이름의 요청 속성에 넣으면 된다. 
```java
<input type="hidden" name="_csrf" th:value="${_csrf.token}"/>
```
* 스프링  MVC의 JSP 태그 라이브러리 또는 Thymeleaf를 사용하면 숨김 필드조차도 자동으로 생성됨 
```java
<form method="POST" th:action="@{/login}" id="loginForm">
```
[언제 CSRF를 사용해야하나]
* 일반 사용자가 브라우저에서 처리 할 수있는 모든 요청에 ​​CSRF 보호를 사용하는 것이 좋습니다. 브라우저 이외의 클라이언트가 사용하는 서비스 만 만드는 경우 CSRF 보호를 사용하지 않을 수 있습니다. [출처 : spring.io]
* 모든 HTTP 요청[GET, POST 메소드 등 프로토콜은 제어할 수 있는게 아니므로]에 대해 CSRF 처리가 되어 있을 경우 요청을 제어하기 위해 필요하다. 
* 단 REST API 서버로 실행되는 애플리케이션의 경우는 CSRF를 disable 해야 한다. 

4.4 사용자 인지하기 
* 사용자가 로그인 되어 있는 것 이외의 사용자 경험(주문서를 작성한다 혹은 다른 여러가지 행위) 에 맞추려면 그들이 누구인지 사전에 아는 것도 중요하다.

-[x] [사용자를 인지하는 방법 시나리오]

1. OrderController 에서 주문 폼과 바인딩되는 Order 객체를 최초 생성할 때 해당 주문을 하는 사용자의 정보가 주문 폼에 미리 넣어져 있지 않다면?
2. 사용자 정보를 로그인시에 알 수 있고 주문서를 작성할 때 또한 사전에 등록된 정보를 넣어준다면 주문할 때마다 다시 입력할 필요가 없다. 
3. 사용자 주문 데이터를 데이터 베이스에 저장할 때 주문이 생성되는 User 정보와 Order를 연관시킬 수 있어야 한다. 
4. Order 클래스에 새로운 속성을 추가하여 Order 엔티티와 User 엔티티를 연관 지어준다. 
5. user 속성의 @ManyToOne 애노태아션을 사용하여 한건의 주문을 한명의 사용자에 맵핑 (반대로 한명의 사용자는 여러 주문을 가질 수 있다.
6. 주문을 처리하는 proccessOrder() 메서드가 주문을 저장하는 일을 수행한다. 
7. 인증된 사용자가 누구인지에 따라 Order 객체의 setUser()를 호출하여 해당 주문을 사용자와 연결하도록 proccessOrder 메서드를 수정한다. 
8. proccessOrder() 메서드에서 java.security.Principal 객체를 인자로 받도록 한다.
9. Principal 객체의 name 속성을 사용해서 UserRepository의 사용자를 찾는다. 
10. 해당 사용자가 있을 경우 결과를 반환하여 클라이언트에게 전달한다. 

[요약]
- 사용자와 주문을 연결시키는 것에 추가하여 현재 주문을 하는 인증된 사용자의 이름과 주소를 주문 폼에 미리 채워서 보여준다.

- [x] 스프링 시큐리티에서 사용자가 누구인지 결정하는 방법 4가지   
1. Principal 객체를 컨트롤러 메서드에 주입한다. 
```java
@PostMapping
public String proccessOrder(@Valid Order order, Errors errors, SessionStatus sessionStatus, Principal principal) {
    User user = userRepository.findByUsername(principal.getName());
    order.setUser(user);
    ...
}
```

2. Authentication 객체를 컨트롤러 메서드에 주입한다. 
```java
@PostMapping
public String proccessOrder(@Valid Order order, Errors errors, SessionStatus sessionStatus, Authentication authentication) {
    User user = (User) authentication.getPrincipal();   // Object 타입을 반환하므로 User 타입으로 변환 
    order.setUser(user);
    ...
}
```
3. SecurityContextHolder를 사용해서 보안 컨텍스트를 얻는다. 
- 인증된 사용자가 누구인지 식별하는  방법으로 보안 특정 코드가 많아서 조금 어렵게 보인다.
- 보안 컨텍스트로부터 Authentication 객체를 얻은 후 Principal 객체(인증된 사용자를 나타냄)를 요청하면 된다. 반환되는 객체를 User 타입으로 변경  
- 컨트롤러의 처리 메서드와 애플리케이션의 어디에서는 사용할 수 있다.
```java
Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
User user = (User) authentication.getPrincipal();
```

4. @AuthenticationPrincipal 애노테이션을 메서드에 지정한다. (가장 명쾌한 해결 방법)
- proccessOrder()의 인자로 User 객체를 전달
- 타입 변환이 필요없고 Authentication과 동일하게 보안 특정 코드만 갖는다.
- User 객체가 proccessOrder()에 전달되면 해당 주문(Order 객체)에서 사용할 준비가 된 것이다. 

#### 리스트 4.16 Order 클래스에 새로운 속성 추가하기 
```java
import javax.persistence.ManyToOne;

@Data
@Entity
@Table(name="Taco_Order")
public class Order implements Serializable {

   private Date placedAt;
    
    @ManyToOne  
    private User user;
...
}
```

#### 리스트 4.17  OrderController의 proccessOrder() 변경하기
```java
import org.springframework.security.core.annotation.AuthenticationPrincipal;
...
import tacos.User;
...
@PostMapping
public String proccessOrder(@Valid Order order,  Errors errors, SessionStatus sessionStatus, @AuthenticationPrincipal User user) {
   if(errors.hasErrors()) {
      return "orderForm";
   } 
   order.setUser(user);
   orderRepo.save(order);
   sessionStatus.setComplete();
   
   return "redirect:/";
}
...

```

#### 리스트 4.18  OrderController의 orderForm() 변경하기
[사용자 정보를 활용하기]
- 인증된 사용자를 메서드 인자로 받아서 (@Authentication Principal) 해당 사용자의 이름과 주소를 Order 객체의 각 속성에 설정 

```java
import org.springframework.web.bind.aanotation.ModelAttribute;

@GetMapping("/current")
public String orderForm(@AuthenticationPrincipal User user, @ModelAttribute Order order) {
   if(order.getDeliveryName() == null) {
      order.setDeliveryName(user.getFullname());
   } 
   if(order.getDeliveryStreet() == null) {
      order.setDeliveryStreet(user.getStreet());
   }
   if(order.getDeliveryCity() == null) { 
      order.setDeliveryState(user.getState());
   }
   if(order.getDeliveryZip() == null) {
      order.setDeliveryZip(user.getZip()));
   }

   return "orderForm";
}

```

## 4.5 각 폼에 로그아웃 버튼 루가하고 사용자 정보 보여주기
- 로그아웃 버튼과 사용자 정보를 보여주는 필드를 각 폼에 추가한다. 
- 사용자가 타코를 생성할 수 있는 디자인 페이지로 이동하는 참조와 로그아웃 버튼을 홈페이지에 추가한다. 

[정리]
- [x] 스프링 시큐리티 구성
- [x] 커스텀 사용자 스토어 구성
- [x] 로그인 페이지 작성
- [x] 인증된 사용자 정보 파악 



