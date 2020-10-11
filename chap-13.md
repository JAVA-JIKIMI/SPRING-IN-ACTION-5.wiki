# PART 4. 클라우드 네이티브 스프링
스프링 클라우드, 마이크로서비스 개발을 소개하면서 다일 애플리케이션을 MSA로 분리하여 개발하는 방법을 알아본다.
13장에서는 MSA의 개요를 알아보고 서비스 발견(discovery)를 알아볼 것이다.
이 때, 스프링 기반의 MSA를 등록하고 발견하기 위해 넷플릭스의 **유레카 서비스 레지스트리** 를 사용한다.

## 서비스 탐구하기

> MSA 알아보기
> 서비스 레지스트리 생성하기
> 서비스 등록 및 발견하기

### MSA란?
![https://vignette.wikia.nocookie.net/disney/images/1/16/Moonfish-ship.jpg/revision/latest?cb=20150611172306](https://vignette.wikia.nocookie.net/disney/images/1/16/Moonfish-ship.jpg/revision/latest?cb=20150611172306)

니모의 문피쉬와 같다.  
각각의 문피쉬들이 모여 황새치, 문서, 배 등 재미있는 모양을 만들어낸다.  
그러나 각각의 문피쉬는 자신만의 비늘, 지느러미, 아가미, 눈, 장기, 그리고 희망과 꿈을 가진다.  

## 1. MSA 이해하기

## Monolithic Architecture

서비스의 아키텍처를 구성할 때 모든 서비스를 하나의 패키지에 담아 빌드하고 배포하는 방법

### 단일 어플리케이션의 단점

- 전체를 파악하기 어렵다
- 테스트가 더 어렵다
- 라이브러리 간의 충돌이 생기기 쉽다
- 확장 시에 비효율적이다
- 적용할 테크놀러지를 결정할 때도 애플리케이션 전체를 고려해야 한다(언어, 프레임워크..)
- 프로덕션으로 이양하기 위해 많은 노력이 필요하다

### 단일 어플리케이션과 대조되는 마이크로서비스 아키텍쳐의 장점 - **복잡성 해결**

- 쉽게 이해할 수 있다.
- 테스트가 쉽다
- 라이브러리 비호환성 문제가 생기지 않는다(덜하다)
- 독자적으로 규모를 조정할 수 있다
- 각 마이크로서비스에 적용할 테크놀러지를 다르게 선택할 수 있다
- 언제든 프로덕션으로 이양할 수 있다

**참고**  
Nginx 공식문서 ([https://www.nginx.com/blog/introduction-to-microservices/](https://www.nginx.com/blog/introduction-to-microservices/))

