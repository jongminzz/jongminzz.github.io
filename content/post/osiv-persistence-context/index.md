---
title: "OSIV 옵션을 켜면 어떤 일이 일어날까?"
slug: "osiv-persistence-context"
date: 2026-10-16
draft: false
description: "OSIV의 Session이 무엇인지부터 영속성 컨텍스트, 트랜잭션, DB 커넥션의 관계와 지연 로딩의 동작을 정리합니다."
categories:
    - spring-data
tags:
    - osiv
    - jpa
    - hibernate
    - persistence-context
    - transaction
---

OSIV(Open Session in View)는 **HTTP 요청을 처리하는 동안 영속성 컨텍스트를 유지**하는 기능입니다. 이름에 쓰인 `Session`은 DB 서버에서 연결별 상태를 관리하는 세션이 아니라, 애플리케이션 안에서 엔티티와 그 상태를 관리하는 Hibernate 객체입니다.

JPA에서는 이 역할을 하는 `EntityManager`를 사용하고, Hibernate를 구현체로 쓰면 그 내부에서 `Session`이 동작합니다. 이 `Session` 객체가 관리하는 엔티티와 그 상태를 보관하는 공간이 영속성 컨텍스트입니다. 따라서 OSIV가 Session을 유지한다는 것은, 요청이 끝날 때까지 이 영속성 컨텍스트를 사용할 수 있게 한다는 뜻입니다.

아래에서는 Spring MVC와 Spring Boot 3·Hibernate 6를 사용하는 일반적인 동기 요청을 기준으로 설명합니다.

## OSIV의 역할

[OSIV](https://docs.spring.io/spring-framework/docs/6.2.x/javadoc-api/org/springframework/orm/jpa/support/OpenEntityManagerInViewInterceptor.html)는 요청이 컨트롤러에 전달되기 전에 `EntityManager`를 생성하고 현재 스레드에 바인딩합니다. 이 바인딩은 같은 요청 스레드에서 Spring이 관리하는 Repository나 `EntityManager`를 사용할 때마다, 스레드에 연결된 같은 `EntityManager`를 찾아 사용하도록 합니다. 요청 처리가 끝나면(응답 본문의 JSON 변환이나 뷰 렌더링까지 마친 뒤) 바인딩을 해제하고 닫습니다.

이렇게 OSIV는 `EntityManager`의 수명을 요청에 맞춰 관리합니다. 그 안에서 실행되는 서비스 트랜잭션은 별도로 시작하고 끝납니다. 예를 들어 서비스가 주문을 조회한 뒤 정상적으로 커밋했다면, DB 트랜잭션은 종료되어도 요청은 아직 처리 중이므로 영속성 컨텍스트와 관리 중인 주문 엔티티는 유지됩니다.

```text
컨트롤러 호출 전 → EntityManager 생성·바인딩
  서비스 트랜잭션 시작 → Order 조회 → 커밋
  컨트롤러에서 Order의 연관 데이터 지연 로딩
JSON 변환·뷰 렌더링 등 응답 처리 완료 → EntityManager 바인딩 해제·종료
```

커넥션은 트랜잭션을 시작하거나 SQL을 실행하는 과정에서 커넥션 풀로부터 가져옵니다. 예를 들어 트랜잭션을 시작하면서 자동 커밋 설정을 바꾸기 위해 미리 가져올 수도 있고, 설정에 따라 첫 SQL을 실행할 때까지 획득을 미룰 수도 있습니다. 반환 시점 역시 트랜잭션 관리자와 Hibernate의 [커넥션 처리 설정](https://docs.hibernate.org/orm/6.6/userguide/html_single/#database-connection-handling)에 따라 달라집니다. 따라서 OSIV가 `Session`을 유지하고 있어도, DB 커넥션까지 같은 기간 동안 점유한다고 볼 수는 없습니다.

## OSIV 설정에 따른 지연 로딩

주문의 합계 금액과 주문 항목 수를 반환하는 API를 예로 들어 보겠습니다. `Order.items`는 `@OneToMany(fetch = FetchType.LAZY)`로 매핑되어 있고, 주문만 조회했을 때는 아직 초기화되지 않은 상태입니다. 컨트롤러에는 트랜잭션이 없으며, 지연 로딩 관련 설정은 기본값을 사용합니다. 아래 코드는 import와 엔티티 정의를 생략한 예시입니다.

서비스는 `@Transactional` 메서드에서 주문을 조회합니다.

```java
@Service
public class OrderService {
    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    @Transactional(readOnly = true)
    public Order findOrder(Long id) {
        return orderRepository.findById(id).orElseThrow();
    }
}
```

컨트롤러가 주입받은 서비스 프록시를 호출하면, 프록시가 트랜잭션을 시작한 뒤 `findOrder()`를 실행합니다. 메서드가 정상적으로 반환되면 프록시가 커밋을 마치고 컨트롤러로 돌아옵니다. 따라서 아래 코드에서 `findOrder()` 호출 다음 줄을 실행할 때는 서비스 트랜잭션이 끝난 상태입니다.

```java
@RestController
public class OrderController {
    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @GetMapping("/orders/{id}")
    public OrderResponse getOrder(@PathVariable("id") Long id) {
        Order order = orderService.findOrder(id); // 호출 완료 시 트랜잭션 종료
        int itemCount = order.getItems().size();  // 이 시점에 지연 로딩
        return new OrderResponse(order.getTotalAmount(), itemCount);
    }
}

public record OrderResponse(BigDecimal totalAmount, int itemCount) {}
```

### OSIV를 켠 경우

`spring.jpa.open-in-view=true`라면 서비스 트랜잭션이 끝난 뒤에도 `order`와 주문 항목 컬렉션이 열린 `Session`에 연결되어 있습니다. 그래서 `order.getItems().size()`에서 추가 조회를 실행해 주문 항목 수를 구할 수 있습니다.

영속성 컨텍스트에 `Order`가 있다고 해서 주문 항목까지 모두 들어 있는 것은 아닙니다. 아직 읽지 않은 연관 데이터에 접근할 때 **열린 Session을 통해 추가로 조회할 수 있는 것**이 지연 로딩입니다.

다만 이 추가 조회는 이미 끝난 서비스 트랜잭션에 속하지 않습니다. MySQL InnoDB에서 커넥션의 [자동 커밋](https://dev.mysql.com/doc/refman/8.4/en/innodb-autocommit-commit-rollback.html)이 켜져 있다면, 이후의 `SELECT`는 그 문장만의 DB 트랜잭션으로 처리됩니다. OSIV가 새 `@Transactional` 범위를 만들어 주는 것은 아닙니다.

이 API에서는 주문을 읽는 시점과 주문 항목을 읽는 시점 사이에 다른 요청이 데이터를 변경할 수 있습니다.

1. 서비스에서 합계 금액이 10,000원인 주문을 조회하고 트랜잭션을 마칩니다.
2. 다른 요청이 항목을 추가하고 합계 금액을 15,000원으로 바꿔 커밋합니다.
3. 컨트롤러에서 주문 항목을 지연 로딩합니다. 추가된 항목까지 조회되지만, 메모리에 있는 주문의 합계 금액은 여전히 10,000원입니다.

이 경우 응답의 합계 금액과 항목 수가 서로 다른 시점의 데이터로 만들어집니다. 실제 조회 결과는 격리 수준과 캐시, 조회 시점에 따라 달라지지만, OSIV가 같은 영속성 컨텍스트를 유지한다고 해서 두 조회의 일관성까지 보장하지는 않습니다. 함께 맞아야 하는 값은 서비스 트랜잭션 안에서 조회하고, 필요한 일관성에 맞는 격리 수준이나 잠금도 고려해야 합니다.

### OSIV를 끈 경우

`spring.jpa.open-in-view=false`라면 요청 전체에 걸쳐 유지되는 `EntityManager`가 없습니다. 위 예시에서는 서비스 트랜잭션이 끝날 때 그 트랜잭션용 `EntityManager`도 닫히므로, 반환된 `order`는 더 이상 영속성 컨텍스트가 관리하지 않는 준영속 상태가 됩니다.

이 상태에서 `order.getItems().size()`를 실행하면, 아직 읽지 않은 주문 항목을 조회할 `Session`이 없어 다음 예외가 발생합니다.

```text
org.hibernate.LazyInitializationException
```

이미 조회한 합계 금액이나 초기화된 주문 항목은 읽을 수 있습니다. 예외가 발생하는 것은 서비스 밖에서 객체에 접근했기 때문이 아니라, 그 접근에 추가 조회가 필요한데 연결된 `Session`이 없기 때문입니다.

응답에 필요한 주문 항목은 서비스 트랜잭션 안에서 fetch join 등으로 조회하거나, 그 안에서 항목 수까지 계산해 `OrderResponse`를 반환하면 됩니다. 같은 `order`를 다른 서비스에 넘겨 새 트랜잭션만 시작하는 것으로는 해결되지 않습니다. 기존 준영속 객체가 자동으로 관리 상태로 바뀌지는 않으므로, 새 트랜잭션에서 다시 조회했다면 반환받은 관리 상태의 객체를 사용해야 합니다.

## 웹 요청이 없는 경우

OSIV는 웹 요청을 처리하는 과정에 적용되므로, 옵션이 켜져 있어도 스케줄러·배치 작업이나 서비스를 직접 호출하는 테스트에는 적용되지 않습니다. 이런 곳에서 위 예시의 `findOrder()`를 호출하면, 호출을 감싸는 별도의 트랜잭션이 없는 한 서비스 트랜잭션과 함께 영속성 컨텍스트도 닫힙니다. 이후 `order.getItems().size()`를 호출하면 같은 지연 로딩 예외가 발생합니다.

반면 Spring 테스트에 `@Transactional`을 붙이면 서비스가 반환된 뒤에도 [테스트의 트랜잭션](https://docs.spring.io/spring-framework/reference/6.2/testing/testcontext-framework/tx.html)이 유지될 수 있습니다. 이 경우에는 OSIV가 없어도 지연 로딩이 가능하므로, 같은 코드가 테스트에서는 성공하고 배치에서는 실패할 수도 있습니다.
