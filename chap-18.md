## 목차

### 1. 액추에이터 엔드포인트 MBeans 사용

### 2. 스프링 빈을 MBeans로 노출 하기

### 3. 알림 발행 (전송)하기

JMX는 자바 애플리케이션을 모니터링, 관리하는 표준 방법이고, MBeans라는 컴포넌트를 노출함으로서 외부의 JMX 클라이언트가 오퍼레이션 호출, 속성 검사, MBeans의 이벤트 모니터링을 통해 애플리케이션을 관리할 수 있다.

JMX는 스프링 부트 앱에 기본적으로 활성화되며 그에 따라 모든 액추에이터 엔드포인트가 MBeans로 노출된다. 또한 그 외의 다른 스프링 애플리케이션 컨텍스트의 빈도 노출시킬 수 있다.

이번 장에서는 액추에이터 엔드포인트가 어떻게 MBeans로 노출되는지 살펴보면서 스프링과 JMX를 살펴본다.

## 1. 액추에이터 MBeans 사용하기(Jconsole)

16장의 표 16.1을 보면 /heapdump를 제외한 모든 액추에이터 엔드포인트가 MBeans로 노출된다. 

Jconsole, Jeus JMX, Visual VM 등.. 어떤 JMX 클라이언트를 사용해도 MBeans에 연결할 수 있다.

책에서는 Jconsole을 사용했는데, JDK가 설치된 홈 디렉토리의 /bin/Jconsole 을 실행하면 된다.

액추에이터 엔드포인트는 HTTP의 경우처럼 명시적으로 포함시킬 필요 없이 기본으로 노출된다는 장점이 있다. 

만약 노출되는 액추에이터를 관리하고 싶다면?

```yaml
management:
    endpoints:
        jmx:
            exposure:
                #선택한 항목만 노출시키고 싶을때 사용
                #include: health, info, bean, conditions
                #노출에서 제외시킬때 사용
                #exclude: env, metrics
```

**액추에이터 MBeans 중 하나의 관리용 오퍼레이션을 호출**

![https://drek4537l1klr.cloudfront.net/walls7/Figures/18fig02_alt.jpg](https://drek4537l1klr.cloudfront.net/walls7/Figures/18fig02_alt.jpg)

왼쪽 패널 트리의 해당 엔드포인트 MBeans를 확장한 후 Operation 아래의 원하는 오퍼레이션을 선택

ex : tacos.ingredients 패키지의 로깅 레벨을 조사하고 싶다면 Logger MBean을 확장 후 LoggerLevels 오퍼레이션을 클릭. 오른쪽 위의 Name 필드에 패키지 이름을 입력하고 LoggerLevels 버튼을 클릭

## 2. 스프링 빈을 MBeans로 노출하기

```java
@Service
@ManagedResource // new
public class TacoCounter 
       extends AbstractRepositoryEventListener<Taco> {

  private AtomicLong counter;

  public TacoCounter(TacoRepository tacoRepo) {
    long initialCount = tacoRepo.count();
    this.counter = new AtomicLong(initialCount);
  }
  
  @Override
  protected void onAfterCreate(Taco entity) {
    counter.incrementAndGet();
  }

  @ManagedAttribute // new
  public long getTacoCount() {
    return counter.get();
  }

  @ManagedOperation // new
  public long increment(long delta) {
    return counter.addAndGet(delta);
  }

}
```

@ManagedResource : 이 빈이 MBeans임을 명시

@ManagedAttribute : MBeans 속성으로 노출

@ManagedOperation : MBeans 오퍼레이션으로 노출

## 3. 알림 발행하기

자신을 모니터링하는 클라이언트에게 능동적으로 데이터를 전송하는 방식을 알아보겠다.

기본적으로 MBeans 오퍼레이션과 속성은 pull 방식이다.

즉, MBeans 속성의 값이 변경되어도 자동으로 알려주지 않으므로 JMX 클라이언트를 통해 봐야만 알 수 있다.

그러나 MBeans는 JMX 클라이언트에 알림을 push할 수 있는 방법이 있다.

### NotificationPublisher

스프링의 `NotificationPublisher` 를 사용하면 MBeans가 JMX 클라이언트에 알림을 푸시할 수 있다.

`NotificationPublisher` 객체의 sentNotification() 메서드는 Notification 객체를 인자로 받아서 MBeans를 구독하는 JMX 클라이언트에게 발행(전송)한다.

### NotificationPublisherAware

MBeans가 알림을 발행하려면 `NotificationPublisherAware` 인터페이스의 setNotificationPublisher() 메서드를 구현해야 한다.

예를 들어 100개의 타코가 생성될 때마다 알림을 전송하려고 한다면?

1. `NotificationPublisherAware` 인터페이스를 구현하고 setNotificationPublisher() 오버라이드
2. `NotificationPublisher` 객체의 sentNotification() 메서드로 알림 발행
3. Jconsole에서 TacoCounter MBeans 구독

```java
@Service
@ManagedResource
public class TacoCounter 
       extends AbstractRepositoryEventListener<Taco>
       implements NotificationPublisherAware {

  private AtomicLong counter;
  private NotificationPublisher np; // new

  public TacoCounter(TacoRepository tacoRepo) {
    long initialCount = tacoRepo.count();
    this.counter = new AtomicLong(initialCount);
  }
  
  @Override
  public void setNotificationPublisher(NotificationPublisher np) { // new
    this.np = np;
  }

  @Override
  protected void onAfterCreate(Taco entity) {
    counter.incrementAndGet();
  }

  @ManagedAttribute
  public long getTacoCount() {
    return counter.get();
  }

  @ManagedOperation
  public long increment(long delta) {
    // new
    long before = counter.get();
    long after = counter.addAndGet(delta);
    if ((after / 100) > (before / 100)) {
      Notification notification = new Notification(
          "taco.count", this,
          before, after + "th taco created!");
      np.sendNotification(notification);
    }
    return after;
  }

}
```