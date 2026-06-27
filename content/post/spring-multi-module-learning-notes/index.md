---
title: "모놀리식이 무거워질 때, 멀티 모듈을 학습하다"
slug: "spring-multi-module"
date: 2026-05-19
draft: true
categories:
    - 아키텍처
tags:
    - spring-boot
    - gradle
    - multi-module
    - architecture
---

## 들어가며

운영 중인 백엔드 프로젝트가 어느새 꽤 무거워졌다.

Java 파일이 5,000개를 넘었고, 테스트 파일도 2,000개에 가까워졌다. 최상위 패키지는 20개를 넘어섰고, 그 안에는 결제, OAuth, 메신저 알림, 클라우드 스토리지, 외부 SaaS 연동 같은 외부 시스템 어댑터들이 도메인 코드와 같은 빌드 단위 안에 섞여 있다. 프로젝트 전체를 훑어보면 `common`, `util`, `utils`, `configuration` 같은 이름의 패키지가 서로 다른 위치에 25군데 넘게 만들어져 있다. 도메인마다, 모듈성 패키지마다 자기만의 "공통 코드 상자"를 따로 만든 셈이다. `./gradlew build`는 10분이 넘게 걸린다.

세 가지가 특히 답답했다.

1. **빌드와 테스트가 길다.** 한 줄짜리 수정에도 전체 빌드 + 전체 테스트가 돌아간다.
2. **의존성이 얽혀 있다.** 도메인 A를 수정하면 도메인 B의 테스트가 깨진다. 컴파일러는 그걸 막아주지 않는다.
3. **`common`이 비대해진다.** 어디에도 속하지 않는 코드가 `common`으로 흘러들어가고, `common`이 점점 모든 모듈의 부모가 된다.

그래서 **멀티 모듈**을 공부하기 시작했다. 이 글은 아직 도입한 적 없는 사람의 학습 노트다. 멀티 모듈이 뭔지, 위 세 가지 문제를 어떻게 풀어주는지, 어떤 분리 전략이 있는지, Spring Boot + Gradle 기준 기본 구조가 어떻게 생겼는지를 정리한다.

## 멀티 모듈이란 무엇인가

멀티 모듈은 **하나의 저장소 안에 여러 개의 빌드 단위를 두는 구조**다. Gradle 용어로는 하나의 루트 프로젝트(root project) 아래에 여러 서브 프로젝트(subproject)가 존재하는 형태이고, 각 서브 프로젝트는 자기만의 `build.gradle`을 가진다.

여기서 중요한 건 "패키지를 나누는 것"과 "모듈을 나누는 것"이 다르다는 점이다.

- **패키지 분리**는 같은 모듈 안에서 디렉토리를 나누는 것뿐이다. 클래스 가시성을 `public`으로 두는 한, 같은 모듈 안의 어떤 코드든 import해서 쓸 수 있다.
- **모듈 분리**는 **컴파일 타임에 의존성 방향이 강제**된다. 모듈 B가 모듈 A를 의존하지 않으면, B에서는 A의 클래스를 import할 수 없다. 잘못된 방향의 참조는 컴파일러가 막아준다.

이 차이가 멀티 모듈의 핵심 가치다. 의존성 그래프가 그림이 아니라 **빌드 도구가 강제하는 규칙**이 된다.

`settings.gradle`에서 서브 프로젝트를 선언하는 모습은 이렇다.

```groovy
rootProject.name = 'my-service'

include 'app'
include 'domain-user'
include 'domain-order'
include 'infra-payment'
include 'infra-messaging'
include 'core'
```

이 한 줄 한 줄이 곧 빌드 단위가 된다.

여기서 한 가지 짚어둘 점이 있다. `include`로 선언한다고 해서 서브 프로젝트들 사이에 자동으로 의존성이 생기지는 않는다. `include`는 단지 "이 디렉토리들도 같은 빌드의 일부다"라고 Gradle에 알려주는 것뿐이다. 실제로 어떤 모듈이 어떤 모듈을 의존하는지는, 각 모듈의 `build.gradle`에서 `implementation project(':domain-user')` 같은 식으로 직접 선언해야 한다. 의존성을 적지 않으면 두 모듈은 서로 남남이다. 그래서 멀티 모듈을 설계한다는 건 곧 **어떤 의존성을 명시적으로 허용할지 고르는 일**이 된다.

## 이 문제들을 멀티 모듈은 어떻게 해결하는가

### 1) 빌드와 테스트 시간

Gradle은 기본적으로 **변경된 입력이 있는 태스크만 다시 실행**한다(incremental build). 모놀리식에서도 이게 작동하긴 하지만, 한 모듈 안에서는 클래스 하나만 바뀌어도 그 모듈의 모든 테스트가 영향권에 들어간다.

모듈을 쪼개면 변경 단위가 작아진다. `domain-user`만 수정했고 `domain-order`는 `domain-user`에 의존하지 않는다면, `domain-order`의 컴파일과 테스트는 캐시 결과를 그대로 쓴다. 여기에 **build cache**, **configuration cache**, **parallel build** 같은 Gradle의 옵션을 켜면 효과가 더 커진다.

물론 모듈을 잘못 쪼개면(예: 모든 모듈이 거대한 `core`를 의존한다) 별 효과가 없다. 결국 *의존성 그래프의 모양*이 빌드 시간을 결정한다.

### 2) 의존성 얽힘

모놀리식에서 의존성은 **그냥 import문**이다. 누가 누구를 import하든 컴파일러는 신경 쓰지 않는다. 그래서 `order` 패키지의 클래스가 `user` 패키지의 내부 구현을 곧바로 가져다 쓰는 일이 일어나기 쉽다. 처음에는 의식하면서 막을 수 있지만, 사람이 늘고 시간이 지나면 결국 막지 못한다.

모듈로 쪼개면 **의존성이 `build.gradle`에 글로 적힌다**. `domain-order`의 `build.gradle`에 `implementation project(':domain-user')`가 없으면 `domain-order`에서는 `domain-user`의 어떤 클래스도 import할 수 없다. 잘못된 방향은 컴파일 실패다.

추가로 **순환 의존성도 빌드 도구가 거절**한다. 모놀리식에서는 한 모듈 안의 패키지끼리 순환 참조가 일어나도 빌드는 성공한다. 모듈로 쪼개면 그럴 수 없다.

그러면 자연스럽게 한 가지 질문이 따라온다. *"같은 레벨의 도메인 A와 도메인 B가 서로의 데이터를 필요로 하는 경우는 어떻게 하지?"* 예를 들어 `user`와 `team`이 서로의 정보를 알아야 하는 상황. 모놀리식에서는 보통 "같은 레벨 서비스끼리는 직접 참조 금지, 하위 레벨은 참조 가능" 같은 규칙으로 막아왔지만, 멀티 모듈로 가면 두 모듈은 서로 `implementation project(...)`로 의존할 수 없으니 그냥 import해서 쓸 수가 없다.

이걸 푸는 방법은 크게 세 가지다.

- **ID만 들고 있기**: `team`은 `userId`만 들고 있고, 사용자 정보가 필요할 때 `user` 모듈의 공개 API(또는 인터페이스)를 호출해 가져온다. 두 도메인 모듈이 서로를 모르고, 둘을 조합하는 책임은 상위 모듈(예: `app` 또는 use case 레이어)이 가져간다.
- **인터페이스(port)는 한쪽이 정의, 구현은 다른 쪽이**: `team`이 "`UserLookup`이라는 인터페이스가 필요하다"고 선언만 해두면, 이 인터페이스의 구현은 `team`이 아니라 `user` 모듈을 의존하는 다른 모듈(예: `app`이나 `infra-*`)에서 만들어 주입한다. `team`은 `user`를 직접 모른다.
- **도메인 이벤트**: 강한 결합이 필요 없는 경우에는 이벤트로 푼다. `user`의 상태가 바뀌면 이벤트를 발행하고, `team`은 그 이벤트를 구독해 자기 쪽 데이터를 갱신한다.

모놀리식에서 *"이 두 서비스가 서로 알아도 되는가?"* 를 코드 리뷰와 규율로 막던 일이, 멀티 모듈에서는 의존성 그래프의 모양과 상위 모듈의 조합 책임으로 바뀐다.

### 3) `common`의 비대화

`common`이 비대해지는 근본 원인은 단순하다. **"어디에도 속하지 않는 코드"의 행선지가 `common`밖에 없기 때문**이다. 그리고 시간이 지나면 `common`은 "어디에든 속할 수 있는 코드"가 되어버린다.

모듈을 쪼개고 나면, 새 코드의 행선지를 정할 때 질문이 달라진다.

> *"이 코드는 어떤 모듈에 속하는가?"*

이 질문이 강제되기 시작하면, 진짜로 도메인 중립적인 코드(예: 공통 예외, 공통 ID 타입, 시간 유틸)는 `core` 같은 좁은 모듈로 모이고, 사실은 도메인에 속해야 했던 코드들은 각자의 도메인 모듈로 흩어진다. `common`이 "모든 모듈의 부모"가 되는 것을 막을 수 있다.

핵심은 `core`(또는 `common`) 모듈을 **얇게 유지하는 것**이다. 두꺼워지는 순간 다시 모놀리식의 `common`이 된다.

여기서 "얇다"는 건 단순히 코드 양이 적다는 뜻이 아니다. **어떤 도메인 지식도 들어 있지 않다**는 뜻이다. `core`에는 도메인 중립적인 것만 들어간다. 구체적으로 보면 다음과 같다.

- **들어가도 되는 것**: 도메인과 무관한 공통 예외 베이스 클래스, 시간/금액 같은 기본 값 타입, 공통 결과 타입(`Result`, `Page`), 일반화된 식별자 타입.
- **들어가면 안 되는 것**: 특정 도메인의 엔티티/DTO, 도메인별 비즈니스 규칙, "여러 곳에서 쓰니까"라는 이유 하나로 들어오는 헬퍼 함수.

판단이 어려울 때는 한 가지 질문이 도움이 된다. *"이 코드는 도메인 X가 사라져도 살아남는가?"* 살아남으면 `core`, 아니면 그 도메인 모듈에 둔다.

## 분리 전략 비교: 계층형 vs 도메인형

멀티 모듈을 도입하기로 마음먹어도, 곧바로 다음 질문이 따라온다.

> *"무엇을 기준으로 모듈을 나눌 것인가?"*

크게 두 가지 축이 있다. **계층형**과 **도메인형**이다.

### 계층형(Layered)

```
app/                  ← presentation
application/          ← use case
domain/               ← domain model
infrastructure/       ← DB, 외부 API
```

각 계층의 책임을 짧게 정리하면 이렇다.

- **`app` (presentation)**: HTTP 컨트롤러, 요청/응답 DTO, 인증/인가 같은 입출구 처리. 실행 가능한 산출물(`bootJar`)이 여기서 만들어진다.
- **`application` (use case)**: 도메인을 조합해 하나의 시나리오를 완성하는 계층. 트랜잭션 경계도 보통 여기서 잡는다.
- **`domain` (domain model)**: 비즈니스 규칙과 도메인 객체. 외부 기술에 의존하지 않는 순수 모델을 지향한다.
- **`infrastructure`**: DB, 외부 API, 메시지 큐 같은 기술 어댑터. 도메인이 정의한 인터페이스(repository, port)를 구현한다.

전통적인 클린 아키텍처/헥사고날 아키텍처와 매핑이 자연스럽다. 의존성 방향은 한 줄로 정해진다 (`app` → `application` → `domain` ← `infrastructure`). 여기서 `infrastructure`가 `domain`을 의존하는 방향이 핵심이다. 도메인은 인프라를 모르고, 인프라가 도메인의 인터페이스를 구현한다.

- **장점**
  - 의존성 방향이 명확하다. "presentation은 domain을 의존하지만 domain은 presentation을 모른다" 같은 규칙을 모듈 경계로 강제할 수 있다.
  - 계층마다 다른 기술 스택을 깔끔하게 격리할 수 있다(예: `infrastructure`에만 JPA, `domain`은 순수 자바).
- **단점**
  - 도메인이 많은 시스템에서는 한 계층 모듈이 다시 거대해진다. `domain` 모듈 안에 `user`, `order`, `payment`가 다 들어 있는 상황이 되면 모놀리식 내부의 패키지 분리와 별로 다르지 않다.
  - 도메인 경계가 흐려지기 쉽다. 한 계층 안에서는 다시 import가 자유롭기 때문이다.

### 도메인형(By Domain)

```
domain-user/
domain-order/
domain-payment/
```

도메인 단위로 모듈을 나눈다. 각 도메인 모듈 안에 자기만의 컨트롤러, 서비스, 리포지토리가 모두 들어 있는 형태가 일반적이다.

- **장점**
  - 도메인 경계가 빌드 단위로 강제된다. `domain-order`에서 `domain-user`의 엔티티를 직접 import하려면 의존성을 명시적으로 추가해야 하므로, 결합도가 가시화된다.
  - 도메인이 곧 소유권 단위가 되기 쉬워, 팀 단위 분리/모듈 단위 책임이 자연스럽다.
- **단점**
  - 모듈 수가 빠르게 늘어난다. 빌드 그래프가 복잡해지고, 새 도메인을 만들 때마다 보일러플레이트가 늘어난다.
  - 횡단 관심사(보안 필터, 공통 로깅, 공통 예외 처리)의 위치가 애매해진다. 결국 `core` 같은 횡단 모듈이 따로 필요해진다.
  - **도메인 간 협력**이 더 이상 단순 import로 풀리지 않는다. `user`와 `order`처럼 서로 데이터를 알아야 하는 도메인이 많을수록, 앞서 다룬 ID 참조 / 인터페이스(port) / 도메인 이벤트 같은 패턴을 자주 써야 한다. 도메인을 잘못 나누면 이 비용이 빠르게 누적된다.

### 현실은 보통 혼합이다

실제 프로젝트들은 한쪽만 고르기보다 두 축을 섞는 경우가 많다.

- **도메인 × 계층의 2차원 분리**: `domain-user-api`, `domain-user-impl` 같은 식. 도메인을 먼저 나누고, 각 도메인 안에서 다시 인터페이스 모듈과 구현 모듈로 쪼갠다. 의존성 역전을 강제하기 쉽다.
- **도메인형 + 횡단 모듈**: 도메인 모듈은 도메인별로 나누고, 외부 시스템 어댑터는 `infra-payment`, `infra-messaging` 같은 별도 모듈로, 공통 타입/유틸은 `core`로 둔다. 학습 단계에서는 이 형태가 가장 이해하기 쉽다고 느꼈다.

처음부터 완벽한 분리를 노릴 필요는 없다. 가장 통증이 큰 곳부터 한 모듈씩 떼어내는 게 현실적이다.

## Spring Boot + Gradle 기본 구조 예시

학습용으로 다음과 같은 가상의 구조를 잡아봤다.

```
my-service/
  settings.gradle
  build.gradle             ← subprojects 공통 설정
  app/                     ← bootJar (실행 가능한 산출물)
  domain-user/
  domain-order/
  infra-payment/
  infra-messaging/
  core/                    ← 공통 타입/유틸 (얇게 유지)
```

의존성 방향은 이렇게 정한다.

```
app ──▶ domain-user ─────▶ core
    ──▶ domain-order ────▶ core
    ──▶ infra-payment ───▶ core
    ──▶ infra-messaging ─▶ core

domain-* 는 infra-* 를 의존하지 않는다.
infra-* 가 domain-* 의 인터페이스(port)를 구현한다.
```

### `settings.gradle`

```groovy
rootProject.name = 'my-service'

include 'app'
include 'domain-user'
include 'domain-order'
include 'infra-payment'
include 'infra-messaging'
include 'core'
```

### 루트 `build.gradle`

루트는 직접 빌드되는 산출물을 만들지 않고, 모든 서브 프로젝트의 공통 설정을 모아둔다.

```groovy
plugins {
    id 'org.springframework.boot' version '3.3.0' apply false
    id 'io.spring.dependency-management' version '1.1.5' apply false
    id 'java'
}

subprojects {
    apply plugin: 'java'
    apply plugin: 'io.spring.dependency-management'

    group = 'com.example'
    sourceCompatibility = '21'

    repositories {
        mavenCentral()
    }

    dependencies {
        testImplementation 'org.springframework.boot:spring-boot-starter-test'
    }

    test {
        useJUnitPlatform()
    }
}
```

`apply false`가 핵심이다. 루트는 플러그인을 **선언만 하고** 각 서브 프로젝트에서 필요한 곳에만 `apply`한다.

`apply false`를 빼면 어떻게 될까. 그 플러그인이 루트 프로젝트에도 즉시 적용된다. Spring Boot 플러그인이라면 루트가 `bootJar`를 만들려고 시도하다가 메인 클래스를 찾지 못해 빌드가 깨진다. 반대로, 아예 `plugins`에 선언하지 않고 서브 프로젝트마다 따로 `id 'org.springframework.boot' version '3.3.0'`을 적으면 모듈마다 버전 문자열이 흩어진다. 나중에 버전 올리려면 모든 서브 프로젝트의 `build.gradle`을 다 고쳐야 한다.

`apply false`는 이 둘을 동시에 푸는 패턴이다. **버전은 루트 한 곳에서 관리하고**, **적용은 필요한 모듈에서만** 한다.

### `app` 모듈

실행 가능한 Spring Boot 산출물을 만드는 모듈이다.

```groovy
apply plugin: 'org.springframework.boot'

bootJar { enabled = true }
jar     { enabled = false }

dependencies {
    implementation project(':domain-user')
    implementation project(':domain-order')
    implementation project(':infra-payment')
    implementation project(':infra-messaging')

    implementation 'org.springframework.boot:spring-boot-starter-web'
}
```

### `domain-user` 같은 도메인 모듈

도메인 모듈은 **실행 가능한 산출물이 아니다**. `bootJar`를 끄고 일반 `jar`만 만든다.

```groovy
bootJar { enabled = false }
jar     { enabled = true }

dependencies {
    implementation project(':core')

    implementation 'org.springframework.boot:spring-boot-starter'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
}
```

먼저 `bootJar`와 `jar`가 무엇인지 짚고 가자.

- **`jar`**: 일반적인 자바 라이브러리 jar다. 해당 모듈에서 컴파일된 `.class` 파일과 리소스만 들어 있다. 다른 모듈이 이걸 가져다 import해서 쓰는 용도다.
- **`bootJar`**: Spring Boot가 만들어주는 실행 가능한 fat jar다. 애플리케이션의 클래스뿐 아니라 의존하는 모든 라이브러리와 Spring Boot 런처가 함께 들어 있어, `java -jar`로 바로 실행할 수 있다.

즉 **`bootJar`는 "실행용"**, **`jar`는 "라이브러리용"** 이다. 한 모듈이 둘 다 만들 수도 있지만, 보통 모듈의 역할에 따라 하나만 켠다.

흔히 빠뜨리는 포인트가 이 `bootJar`/`jar` 토글이다. Spring Boot 플러그인이 적용된 모듈은 기본적으로 `bootJar`만 만들고 일반 `jar`는 만들지 않는다. 그러면 다른 모듈에서 이 모듈을 `implementation project(...)`로 의존할 수 없다(클래스가 들어 있는 일반 `jar`가 없기 때문이다). 라이브러리 성격의 모듈은 반드시 일반 `jar`를 만들어야 한다.

### `core` 모듈

공통 타입과 유틸만 모은다. **Spring 의존성도 가능한 한 얇게 가져간다.**

```groovy
bootJar { enabled = false }
jar     { enabled = true }

dependencies {
    // 의도적으로 Spring Boot starter 의존을 두지 않는다
    // 필요한 최소한의 라이브러리만 (예: slf4j-api)
    implementation 'org.slf4j:slf4j-api'
}
```

여기서 한 가지 의문이 든다. *"Spring 없이 `core`가 정말 동작 가능한가?"* 가능하다. 단, 한 가지 조건이 따라온다. `core`에 들어가는 것이 **기술 중립적인 타입**이어야 한다는 점이다. 구체적으로는 이렇다.

- `core`의 클래스에는 `@Component`, `@Service`, `@Repository` 같은 Spring 어노테이션을 붙이지 않는다. 그러면 Spring 의존성이 필요 없다.
- JPA 어노테이션(`@Entity`, `@Column`)도 들어가지 않는다. 도메인 객체에 매핑이 필요하면, 그 매핑은 `infra-*` 모듈에서 **별도 엔티티 클래스**로 분리해 처리하고, 도메인 모델과 엔티티 사이에 변환 코드를 둔다.
- 결국 `core`에 남는 건 순수 자바/코틀린 객체(POJO, POKO)와 인터페이스, 그리고 그것들을 다루는 작은 함수들뿐이다. **빈 등록은 `core`가 아니라 그것을 사용하는 모듈(`domain-*`, `infra-*`, `app`)에서 한다.**

이 원칙을 지키면 `core`는 어떤 프레임워크에도 의존하지 않는 작은 모듈로 유지된다. 그리고 이 원칙이 깨지는 순간(예: "편하니까 `core`에 `@Component`를 하나만 넣자")이 곧 `core`가 다시 비대해지기 시작하는 순간이다.

새 코드를 `core`로 보내고 싶을 때마다 **"정말 도메인 중립적인가?"** 를 한 번 더 묻는 습관이 필요하다.

## 앞으로 학습할 것

이 정도까지 정리하고 나서, 다음에 더 파봐야겠다고 적어둔 항목들이다.

- **모듈 경계 테스트**: ArchUnit으로 "domain은 infra를 의존하지 않는다" 같은 규칙을 테스트로 강제하기.
- **빌드 캐시 전략**: Gradle build cache, configuration cache, parallel build를 켜는 방법과 효과 측정.
- **점진적 마이그레이션**: 기존 모놀리식을 한 번에 다 쪼개는 게 아니라, `core` 추출 → 도메인 1개 분리 → 다음 도메인 순으로 가는 절차.
- **Spring 컴포넌트 스캔 범위**: 멀티 모듈에서 `@ComponentScan`, `@EntityScan`, `@EnableJpaRepositories` 가 어디까지 보이는지.
- **테스트 격리**: `testFixtures` 플러그인으로 모듈 간 테스트용 빌더/픽스처 공유하기.

## 마무리

아직 한 줄도 옮기지 않았다. 그래도 정리하면서 어렴풋이 보이는 게 있다. 멀티 모듈은 **빌드 시간을 줄이는 도구**이기 전에, **의존성 방향을 코드 바깥으로 꺼내는 도구**라는 점이다. 패키지 안에서 사람의 규율로 막던 것을 빌드 도구로 막는 일. 그 차이가 시간이 갈수록 점점 더 크게 보일 것 같다.

다음 PR에 `core` 모듈 추출부터 한 번 시도해볼 생각이다.
