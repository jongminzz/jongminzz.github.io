---
title: "JPA의 delete, deleteAll, deleteAllInBatch는 어떻게 다를까?"
slug: "jpa-delete-methods"
date: 2026-10-19
draft: false
description: "Spring Data JPA의 삭제 메서드와 직접 작성한 DELETE 쿼리를 비교하고, flushAutomatically와 clearAutomatically가 필요한 이유를 정리합니다."
categories:
    - spring-data
tags:
    - jpa
    - spring-data-jpa
    - persistence-context
    - bulk-delete
---

Spring Data JPA에서 `delete()`와 `deleteAll()`은 엔티티를 하나씩 삭제 처리합니다. 반면 `deleteAllInBatch()`와 `@Query("delete …")`를 통한 삭제는 조건에 맞는 데이터를 DB에서 한꺼번에 삭제합니다. 이렇게 엔티티별 삭제 절차를 거치지 않고 쿼리로 처리하는 방식을 **벌크 삭제**라고 합니다.

이 차이는 쿼리 수뿐 아니라 **삭제 콜백**, **연관 엔티티의 삭제**, **영속성 컨텍스트에 남아 있는 객체**에도 영향을 줍니다.

## 삭제 메서드의 차이

| 삭제 방식 | 동작 | JPA 삭제 콜백·cascade |
| --- | --- | --- |
| `delete(entity)` | 전달한 엔티티를 엔티티 단위로 삭제 처리 | 적용 |
| `deleteAll()` | 전체 엔티티를 조회한 뒤 하나씩 삭제 처리 | 적용 |
| `deleteAllInBatch()` | 전체 데이터를 벌크 DELETE로 삭제 | 적용하지 않음 |
| `@Modifying` + `@Query("delete …")` | 작성한 조건에 맞는 데이터를 벌크 DELETE로 삭제 | 적용하지 않음 |

`delete(entity)`는 내부에서 `EntityManager.remove()`를 사용하며, 다음과 같이 동작합니다.

- 관리 중인 엔티티를 삭제 대상으로 표시합니다.
- 실제 DELETE 쿼리는 flush 과정에서 실행됩니다.
- `@PreRemove` 같은 삭제 콜백이 실행됩니다.
- `CascadeType.REMOVE` 또는 `ALL`로 설정한 연관 엔티티에도 삭제가 전파됩니다.

`deleteAll()`의 [기본 구현](https://raw.githubusercontent.com/spring-projects/spring-data-jpa/3.5.5/spring-data-jpa/src/main/java/org/springframework/data/jpa/repository/support/SimpleJpaRepository.java)은 `findAll()`로 조회한 엔티티마다 `delete()`를 호출합니다. 엔티티마다 DELETE 쿼리가 만들어지므로, 삭제할 데이터가 많아질수록 쿼리 실행 비용도 커집니다. `deleteAll(entities)` 역시 전달받은 엔티티마다 `delete()`를 호출합니다.

`deleteAllInBatch()`는 엔티티를 먼저 조회하지 않고 벌크 DELETE를 실행합니다. 인자로 엔티티 목록을 받는 `deleteAllInBatch(entities)`는 그 목록에 해당하는 데이터만 삭제합니다.

다음은 `orders` 테이블과 단일 기본 키 `id`를 사용하는 Hibernate 환경의 [쿼리 생성 방식](https://raw.githubusercontent.com/spring-projects/spring-data-jpa/3.5.5/spring-data-jpa/src/main/java/org/springframework/data/jpa/repository/query/QueryUtils.java)을 단순화한 예시입니다.

```sql
-- orderRepository.deleteAllInBatch()
delete from orders;

-- orderRepository.deleteAllInBatch(List.of(order1, order2))
delete from orders where id in (?, ?);
```

두 번째 쿼리의 파라미터에는 전달한 두 주문의 ID가 바인딩됩니다. 여러 행을 하나의 DELETE 쿼리로 처리하므로, 여기서 `InBatch`는 개별 DELETE 여러 개를 묶어 전송하는 JDBC 배치와 구분해야 합니다.

벌크 삭제에서는 JPA의 삭제 콜백과 cascade가 동작하지 않습니다. 예를 들어 주문과 주문 항목 사이에 `CascadeType.REMOVE`를 설정했더라도, 주문을 벌크 삭제하면 JPA가 주문 항목까지 삭제해 주지는 않습니다. 자식 데이터를 먼저 삭제하거나 DB의 `ON DELETE CASCADE` 같은 별도 처리가 필요합니다.

## @Query로 조건에 맞게 삭제하기

취소된 주문만 삭제하려면 다음과 같이 JPQL DELETE를 작성할 수 있습니다. `OrderRepository`에 선언하는 메서드 예시입니다.

```java
@Modifying
@Query("delete from Order o where o.status = :status")
int deleteByStatusInBulk(@Param("status") OrderStatus status);
```

이 메서드는 서비스의 [쓰기 트랜잭션](https://docs.spring.io/spring-data/jpa/reference/3.5/jpa/transactions.html) 안에서 호출합니다. `@Modifying`은 쿼리를 변경·삭제용으로 실행하도록 지정하며, 트랜잭션을 시작하는 역할은 `@Transactional`이 맡습니다. 반환값은 삭제한 엔티티 수입니다.

같은 조건이라도 `@Query` 없이 메서드 이름만으로 선언한 [`deleteByStatus(status)`](https://docs.spring.io/spring-data/jpa/reference/3.5/jpa/query-methods.html#jpa.modifying-queries.derived-delete)는 동작이 다릅니다. 이 파생 삭제 메서드는 조건에 맞는 엔티티를 조회하고 하나씩 삭제하므로, 앞의 `deleteAll()`처럼 삭제 콜백이 적용됩니다.

## flushAutomatically와 clearAutomatically

벌크 DELETE는 DB에서 행을 지워도 영속성 컨텍스트에 있는 객체를 삭제 상태로 바꾸지는 않습니다. 같은 트랜잭션에서 취소된 주문을 먼저 조회하고 위 쿼리로 삭제했다면, DB에는 주문이 없어도 영속성 컨텍스트에는 기존 주문 객체가 남습니다. 이때 `findById()`로 다시 조회하면 DB를 조회하지 않고 그 객체를 반환할 수 있습니다.

삭제 전의 변경 사항을 DB에 반영하고, 삭제 후에 남은 객체를 정리하려면 `@Modifying`에 다음 두 옵션을 지정할 수 있습니다.

```java
@Modifying(flushAutomatically = true, clearAutomatically = true)
```

| 옵션 | 실행 시점 | 하는 일 |
| --- | --- | --- |
| `flushAutomatically = true` | DELETE 실행 전 | 영속성 컨텍스트의 대기 중인 변경을 DB에 동기화 |
| `clearAutomatically = true` | DELETE 실행 후 | 영속성 컨텍스트에서 관리하던 엔티티를 모두 분리 |

두 옵션의 [기본값은 모두 `false`](https://docs.spring.io/spring-data/jpa/docs/current/api/org/springframework/data/jpa/repository/Modifying.html)이며, 함께 켜면 **flush → DELETE 실행 → clear** 순서로 동작합니다. flush는 커밋이 아니므로, 이후 트랜잭션을 롤백하면 앞서 반영한 변경과 삭제도 취소됩니다.

clear는 삭제한 주문만 정리하는 것이 아니라 영속성 컨텍스트 전체에 적용됩니다. 예를 들어 같은 컨텍스트에서 회원 이름을 변경해 놓고 주문을 벌크 삭제했다면, 아직 DB에 반영되지 않은 회원 이름 변경까지 clear 과정에서 잃을 수 있습니다. `flushAutomatically`를 함께 쓰면 이런 변경을 먼저 DB에 반영한 뒤 엔티티를 분리할 수 있습니다.

다만 `flushAutomatically = false`라고 해서 flush 자체가 금지되는 것은 아닙니다. JPA의 [AUTO flush](https://jakarta.ee/specifications/persistence/3.1/apidocs/jakarta.persistence/jakarta/persistence/FlushModeType.html)에 따라 쿼리 실행 전에 flush가 일어날 수도 있습니다. 이 옵션은 Spring Data JPA가 쿼리 실행 직전에 `flush()`를 명시적으로 호출할지를 정합니다.

이 두 옵션은 `@Modifying`과 `@Query`로 선언한 메서드에 적용됩니다. 기본 메서드인 `deleteAllInBatch()`에는 자동으로 붙지 않으므로, 같은 처리가 필요하면 서비스의 쓰기 트랜잭션 안에서 직접 호출 순서를 정합니다.

```java
entityManager.flush();
orderRepository.deleteAllInBatch();
entityManager.clear();
```

clear 이후에도 기존 Java 객체는 남아 있지만, 더 이상 변경 감지 대상은 아닙니다. 따라서 삭제 작업 뒤에도 다른 엔티티를 계속 수정해야 한다면, clear 이후 다시 조회한 관리 상태의 객체를 사용해야 합니다.
