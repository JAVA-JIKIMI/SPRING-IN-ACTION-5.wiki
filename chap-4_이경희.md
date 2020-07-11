Enabling Spring security

# 4.1 스프링 시큐리티 활성화하기

1. 스프링  부트  보안 스타터 의존성을  빌드 명세에  추가

```java
<dependency>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

2. HTTP 기본 인증 상자 제공

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2dca23b7-d2a7-418f-ae58-0318fd0978b8/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2dca23b7-d2a7-418f-ae58-0318fd0978b8/Untitled.png)

Username 필드에 user를 입력한다. Password는 무작위로 자동 생성된다. 

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fb95253a-5276-4c7c-9b55-a647357889ff/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fb95253a-5276-4c7c-9b55-a647357889ff/Untitled.png)

36자리의  비밀번호를 password 필드에 붙여넣기하고  로그인 한다. 

- 애플리케이션을 사용할 수 있는 권한이 부여되어 우리가 접속한 페이지가 나타난다.
- 모든 요청 경로는 인증 되어야한다.
- 어떤 특정 역할이나 권한이 없다.
- 로그인 페이지가 따로 없다.
- 스프링 시큐리티의 HTTP 기본인증(로그인 폼)을 사용해서 인증된다.
- 사용자는 하나만 있으며 이름은 user다. 비밀번호는 암호화해준다.

잘못된 비밀번호를 입력했을 경우 알아서 에러 메세지를 반환해준다. 

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f226475a-30a2-4c6d-8d71-fdef69caa21a/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f226475a-30a2-4c6d-8d71-fdef69caa21a/Untitled.png)

타코 클라우드 애플리케이션의 보안을 제대로 구축 하려면 더 많은 작업이 필요하다. 

- [ ]  최소한 다음 기능을 할수 있도록 스프링 시큐리티를 구성해야 한다.
    - 스프링 시큐리티의 HTTP 인증 대화상자 대신 우리의 로그인 페이지로 인증한다.
    - 다수의 사용자를 제공하며 새로운 타코  클라우드 고객이 사용자로 등록할 수 있는 페이지가 있어야 한다.
    - 서로 다른 HTTP 요청 경로마다 서로 다른 보안  규칙을  적용
        - 홈페이지와 사용자  등록  페이지는 인증이 필요하지 않다.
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

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/83785b38-e569-4041-a98b-babd7771024d/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/83785b38-e569-4041-a98b-babd7771024d/Untitled.png)

SecurityConfig 클래스는 무엇을 하는걸까?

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
- 커스텀 사용자  명세 서비스
- SecurityConfig 클래스는 보안 구성 클래스인 WebSecurityConfigurerAdapter의 서브 클래스다. 그리고  두개의 configure() 메서드를 오버라이딩 하고 있다.
- configure(HttpSecurity)는 HTTP 보안을 구성하는 메서드다.
- configure(AuthenticationManagerBuilder)는  사용자  인증  정보를  구성하는 메서드이며 위의 사용자 스토어 중 어떤 것을 선택하든 이 메서드에 구성한다.
- configure() 메서드에는  인증을 하기 위해  사용자를 찾는 방법을 지정
- 인자로  전달된 AuthenticationManagerBuilder를 사용한다.

1. 인메모리 사용자 스토어에 사용자 정의하기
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
    - 이때는  inmemoryAuthentication() 메서드를 사용하여 보안 구성 자체에 사용자 정보를 직접 지정할 수 있다.
    - withUser()를호출하면 해당 사용자의 구성이 시작되며 이때 사용자 이름을인자로 전달한다.
    - 비밀번호와 부여 권한은 각각 password()와 authorities() 메서드의 인자로 전달하여 호출한다. (.authories("ROLE_USER") 대신 .role("USER")를 사용해도 된다.
    - and() 메서드를 통해 연속해서 withUser()를 호출하여 여러 사용자를 지정할 수 있다.

> 스프링 5부터는 반드시 비밀번호를 암호화해야 하므로 만일 password()메서드를 호출하여 암호화하지 않으면 접근 거부(HTTP 443) 또는  Internal Server  Error(HTTP 500)가 발생된다.

2. JDBC 기반의 사용자 스토어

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

# 암호화된  비밀번호 사용하기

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


4.2.4 사용자 인증의 커스터 마이징 

사용자 데이터도 같은 방법으로 퍼시스턴스를 처리한다.

JDBC기반 인증을 사용할 수 있다.

- 사용자 정보를 저장하는 도메인 객체와 리퍼지터리 인터페이스를 생성한다.

# 사용자 도메인 객체와 퍼시스턴스 정의하기

- 애플리케이션을 사용해서 타코 클라우드 고객이 등록할 때는 사용자 이름과 비밀번호 외에 전체 이름, 주소, 전화번호도 제공해야 한다.
- 이 정보는 주문 폼에 미리 보여주기 위해 사용되지만 이외의 다양한 목적으로도 사용될 수 있다.

# 사용자 명세 서비스 생성하기

- 스프링 시큐리티의 UserDetailsService는 다음과 같이 간단한 인터페이스다.

```java
public interface UserDetailsService {
	UserDetails loadUserByUsername (String username)
	            throws UsernameNotFoundException;
}
```

- 이 인터페이스를 구현하는 클래스의 메서드에는 사용자 이름이 인자로 전달되며 메서드 실행 후 UserDetails 객체가 반환
- 해당 사용자 이름이 없으면 UsernameNotFoundException을 발생시킨다.
- User 클래스에서는 UserDetails를 구현하고 UserRepository에서는 findByUsername() 메서드를 제공하므로, 우리의 UserDetailsService 구현 클래스에서 사용해야 하는 모든 것이 준비 완료

