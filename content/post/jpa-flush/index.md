---
title: "JPA는 언제 SQL을 내보내는가 — flush 동작 원리"
slug: "jpa-flush"
date: 2026-06-28
draft: false
categories:
    - Backend
tags:
    - jpa
    - hibernate
    - spring
    - persistence-context
---

## 들어가며

JPA는 시작하기는 쉬운데 제대로 다루기는 어려운 도구다. SQL을 직접 짜지 않아도 되니 처음엔 편하지만, 조금만 깊이 들어가면 내가 작성한 코드와 실제로 나가는 SQL이 어긋나는 순간을 자주 만난다. `save()`를 부르지 않았는데 UPDATE가 나가고, 분명히 값을 바꿨는데 DB에는 아무 변화가 없고, 단순 조회 한 줄에서 엉뚱한 제약 위반이 터진다.

학습 곡선이 가파른 이유가 여기에 있다. 추상화가 두꺼운 만큼, 그 아래에서 무슨 일이 벌어지는지 미리 알아 두지 않으면 동작이 예상을 벗어나는 순간 손을 쓸 수 없다. 그래서 JPA는 "쓰면서 익히는" 것만으로는 부족하고, 내부 동작을 한 번은 따로 학습해 둬야 하는 도구다.

그런데 앞에서 나열한 현상들은 따져 보면 뿌리가 같다. 전부 SQL이 정확히 언제 DB로 나가는지를 모르기 때문에 생긴다. 그리고 그 시점을 쥐고 있는 게 `flush`다.

이 글은 flush 하나를 네 방향에서 들여다본다.

- **무엇인가** — flush가 정확히 어떤 동작인지
- **언제 일어나는가** — 자동으로 터지는 시점은 어디인지
- **무엇을 어떻게 내보내는가** — SQL이 어떤 순서로, 어떤 예외와 함께 나가는지
- **어떻게 들여다보는가** — 실무에서 flush를 관찰하고 디버깅하는 법

기준은 Hibernate 6 / Spring Boot 3.x / MySQL이다.

## flush란 무엇인가

flush는 영속성 컨텍스트(persistence context)에 모아 둔 변경을 SQL로 만들어 DB로 내보내는 동작이다.

여기서 영속성 컨텍스트는 트랜잭션이 사는 동안 엔티티를 들고 있는 메모리 공간이다. JPA는 엔티티를 DB에 바로 쓰지 않고 항상 이 공간을 한 단계 거친다. 엔티티를 바꿔도 그 즉시 DB에 반영되는 게 아니라, 변경이 일단 컨텍스트 안에 차곡차곡 쌓인다(쓰기 지연, write-behind). 그리고 flush가 일어나는 순간, 쌓여 있던 변경이 INSERT·UPDATE·DELETE 문으로 번역되어 DB로 전송된다.

그게 flush의 전부다. 트랜잭션을 끝내지도, 캐시를 비우지도 않는다. 오직 "지금까지 모인 변경을 DB로 보낸다"는 한 가지 일만 한다. 단순해 보이지만, 이 한 동작이 JPA 쓰기의 중심에 있다. 언제 일어나는지, 무엇을 어떻게 내보내는지가 전부 여기서 갈린다.

### UPDATE는 setter도 save()도 아닌 flush 때 나간다

쓰기 지연이 만들어 내는 대표적인 장면이 있다.

```java
@Transactional
public void changeName(Long id) {
    Order order = orderRepository.findById(id).orElseThrow();
    order.changeName("새 이름");   // ← 여기서 UPDATE 안 나감
}   // ← 메서드 종료 = 트랜잭션 커밋 = 이 순간 UPDATE 발생
```

`save()`를 명시적으로 부르지 않았는데 UPDATE가 나간다. **변경 감지(dirty checking)** 덕분이다. 동작 원리는 세 단계다.

- **스냅샷 저장** — 엔티티가 영속 상태로 적재되는 모든 경로(`findById`, JPQL 조회, 연관관계 탐색 등)에서 Hibernate는 로딩 시점의 필드 값을 복제한 스냅샷을 함께 보관한다.
- **비교** — flush 시점에 영속성 컨텍스트가 관리 중인 모든 엔티티를 스냅샷과 필드별로 비교한다.
- **UPDATE 생성** — 달라진 엔티티에 대해서만 UPDATE SQL을 만들어 내보낸다.

즉 `save()`는 변경을 "저장"하는 명령이 아니다. 영속 상태 엔티티의 값을 바꾸기만 하면 flush 때 알아서 UPDATE가 만들어진다.

여기엔 전제가 하나 있다. **이 모든 건 영속(managed) 상태 엔티티에만 적용된다.** 엔티티는 영속성 컨텍스트와의 관계에 따라 세 가지 상태를 오간다.

- **영속(managed)** — 영속성 컨텍스트가 추적 중인 상태. `findById`로 조회했거나 `persist`한 엔티티가 여기 해당한다. 변경 감지 대상이다.
- **준영속(detached)** — 한때 영속이었지만 컨텍스트에서 떨어져 나온 상태. `clear()`·`detach()` 이후의 객체, 트랜잭션이 끝나 컨텍스트가 닫힌 뒤 넘어온 객체가 대표적이다.
- **비영속(transient)** — `new`로 막 만들어 아직 영속성 컨텍스트에 넣은 적 없는 객체.

준영속·비영속 엔티티는 추적 대상이 아니므로, setter를 아무리 호출해도 자동 UPDATE가 일어나지 않는다. 들어가며에서 말한 "분명히 바꿨는데 반영이 안 되는" 현상의 정체가 보통 여기다.

### 왜 바로 쓰지 않고 모아 두는가

바로 DB로 쏘지 않고 모았다가 내보내는 데는 이유가 있다.

- **같은 트랜잭션 안에서 일관된 읽기** — 변경을 1차 캐시에 들고 있으니, 방금 바꾼 값을 같은 트랜잭션에서 다시 조회하면 그대로 읽힌다(read-your-writes). 매번 DB를 왕복하지 않아도 된다.
- **쓰기 횟수 절감** — 한 엔티티를 한 트랜잭션에서 열 번 바꿔도 flush가 한 번이면 UPDATE는 한 번만 나간다. 최종 상태만 SQL이 된다.
- **batch 묶기** — 같은 종류의 SQL을 모아 두면 JDBC batch로 네트워크 왕복을 줄일 여지가 생긴다(실제로 묶이려면 조건이 있는데, 뒤의 IDENTITY 절에서 함께 본다).

flush는 이 "모아 두기"를 "내보내기"로 전환하는 동작이다. 그래서 flush의 시점을 모르면 JPA의 쓰기 동작을 영영 이해할 수 없다.

### flush ≠ commit ≠ clear

flush를 정확히 잡으려면 자주 헷갈리는 두 개념과 선을 그어야 한다. flush는 변경을 **DB로 전송(SQL 실행)** 할 뿐, 트랜잭션을 끝내지도 캐시를 비우지도 않는다.

| 이렇게 알기 쉽다 | 실제로는 |
|------|------|
| flush = commit | flush는 SQL을 보낼 뿐 트랜잭션을 끝내지 않는다. **flush 후에도 롤백이 가능하다.** |
| flush = 캐시 비우기 | flush 후에도 엔티티는 여전히 영속 상태로 1차 캐시에 남는다. 캐시를 비우는 건 `clear()`다. |

```java
@Transactional
public void example() {
    Order order = orderRepository.findById(1L).orElseThrow();
    order.changeName("변경됨");

    em.flush();   // UPDATE SQL이 DB로 전송됨. 하지만…
                  //   아직 commit 아님 → 롤백하면 이 UPDATE도 사라진다
                  //   order는 여전히 영속 상태 → 캐시에 그대로 남는다
    // 여기서 예외가 터지면 위 UPDATE까지 전부 없던 일이 된다
}
```

세 동작의 역할을 한 줄로 나누면 이렇다. **flush**가 변경을 DB로 내보내고, **clear**가 캐시를 비우고, **commit**이 확정한다. 셋은 독립적이며, 시점도 따로 논다.

```
[영속성 컨텍스트]  ──flush──▶  [DB (아직 미확정)]  ──commit──▶  [확정]
        │                            │
        │                       (rollback 하면 flush한 SQL도 무효)
        └──clear──▶  캐시 비움 (DB로 아무것도 안 보냄)
```

한 가지 주의. flush로 내보낸 SQL은 **같은 DB 트랜잭션 안에서만 보인다.** 다른 트랜잭션은 격리 수준(MySQL InnoDB 기본 REPEATABLE READ)에 따라 commit 전까지 그 변경을 볼 수 없다. "flush했으니 다른 요청에서도 보이겠지"는 틀렸다. flush는 DB 반영이지 공개가 아니다.

## flush는 언제 일어나는가

flush를 직접 호출(`em.flush()`)할 일은 사실 드물다. 대부분은 Hibernate가 알아서 한다. 문제는 그 "알아서"의 규칙이 직관과 어긋나는 구석이 있다는 점이다.

### 자동 flush의 세 시점

자동으로 일어나는 시점은 크게 셋이다.

| 구분 | 트리거 | 조건 |
|------|--------|------|
| 자동 | **트랜잭션 커밋 직전** | FlushMode가 MANUAL만 아니면 |
| 자동 | **JPQL/Criteria/QueryDSL 실행 직전** | AUTO(기본) 또는 ALWAYS |
| 수동 | `em.flush()` / `saveAndFlush()` | 항상 |

### 조회라고 다 flush하지 않는다 — find vs JPQL

가장 헷갈리는 건 두 번째, "쿼리 실행 직전 자동 flush"다. 핵심은 **모든 조회가 flush를 유발하지는 않는다**는 점이다. 기준은 "DB를 실제로 읽으러 가는가"이다.

| 조회 방식 | 자동 flush | 이유 |
|-----------|:---:|------|
| `em.find()` / `findById()` | ❌ | PK로 엔티티를 직접 로드. JPQL이 아니라 auto-flush 대상이 아님 |
| `getReference()` | ❌ | 프록시만 반환 |
| JPQL / `@Query` / 파생 쿼리 | ✅ | DB에서 최신값을 읽어야 하므로, 대기 중 변경을 먼저 반영 |
| Criteria / QueryDSL | ✅ | 결국 JPQL로 변환됨 |
| Native Query | ✅ (대개 전체) | SQL이 문자열이라 대상 테이블을 모름 → 보수적으로 전체 flush |

JPQL 직전에 flush가 일어나는 이유는 단순하다. JPQL은 1차 캐시가 아니라 **DB를 직접 조회**한다. 그런데 방금 바꾼 변경이 아직 DB에 없으면, 조회 결과가 메모리 상태와 어긋난다. 그래서 Hibernate는 쿼리를 던지기 전에 대기 중인 변경을 먼저 flush해서 정합성을 맞춘다.

반대로 `find()`/`findById()`는 PK로 엔티티 하나를 직접 집어오는 동작이라 이 규칙의 적용을 받지 않는다. 1차 캐시에 있으면 그대로 반환하고, 없으면 SELECT가 나가긴 하지만 **그 전에 대기 중인 변경을 flush하지는 않는다.** "DB를 가니까 flush도 하겠지"가 아니라, "JPQL로 변환되는 조회인가"가 기준이다.

여기서 흔한 오해 하나. **"메서드 이름에 `ById`가 들어가면 flush를 안 한다"는 위험하다.** `findByIdAndStatus` 같은 *파생 쿼리*는 JPQL로 변환되어 자동 flush를 유발한다. 순수 `CrudRepository.findById`만 내부적으로 `em.find`를 써서 flush가 일어나지 않는다. 이름이 아니라 "JPQL로 변환되는가"가 기준이다.

전체를 의사결정으로 정리하면 이렇다.

```
무언가 쿼리를 실행하려 한다
   │
   ├─ PK 조회 (find / getReference) ?      → flush ❌ (1차 캐시)
   │
   ├─ JPQL / Criteria / 파생 쿼리 ?
   │     ├─ FlushMode가 MANUAL / COMMIT ?  → ❌
   │     └─ 그 외 (AUTO)                    → ✅ flush
   │
   ├─ Native Query ?                        → ✅ (대상 모르면 전체 flush)
   │
   └─ 트랜잭션 커밋 ?
         └─ MANUAL 아니면                    → ✅ flush 후 commit

※ em.flush() / saveAndFlush() 는 언제나 flush
```

> AUTO 모드의 JPQL은 변경된 엔티티의 테이블이 쿼리가 참조하는 테이블과 겹칠 때만 flush하는 최적화(selective flush)를 하기도 한다. 하지만 이건 Hibernate 구현·버전에 의존하므로 "무관하니 flush 안 되겠지"에 로직을 기대지 말 것. 겹쳐서 flush가 일어나면 보통 전체 컨텍스트가 flush된다.

### FlushMode — 자동 flush 정책

자동 flush가 일어나는 정책은 `FlushMode`로 바뀐다.

| Mode | 자동 flush 시점 | 비고 |
|------|----------------|------|
| `AUTO` (기본) | 커밋 + 관련 쿼리 실행 전 | JPA 표준 기본값 |
| `COMMIT` | 커밋 시에만 | 쿼리 전 flush 생략 |
| `ALWAYS` | 모든 쿼리 전 무조건 | Hibernate 확장 |
| `MANUAL` | 자동 flush 안 함 | Hibernate 확장 |

실무에서 이 값을 직접 만질 일은 거의 없다. 대부분 기본값 `AUTO`로 두고 쓴다. 문제는 **나도 모르게 이 값이 바뀌는 경로**가 있다는 점인데, 그게 바로 다음에 볼 `readOnly`다.

### readOnly의 함정

`@Transactional(readOnly = true)`를 붙이면, Spring이 Hibernate FlushMode를 조용히 `MANUAL`로 낮춘다. 그 결과 그 트랜잭션 안에서는 자동 flush가 일어나지 않는다. 여기서 두 가지 오해가 자주 생긴다.

**첫째, "readOnly면 변경 감지가 꺼진다"는 틀렸다.** 변경 감지 로직 자체는 그대로 동작한다. 단지 flush가 안 일어날 뿐이다. 그래서 readOnly 트랜잭션 안에서 setter로 값을 바꾼 뒤 어딘가에서 직접 `flush()`가 호출되거나 다른 쓰기 트랜잭션이 끼면, 의도치 않은 UPDATE가 샐 수 있다. 진짜로 안전한 읽기는 readOnly 플래그가 아니라 **DTO Projection으로 비영속 데이터를 받는 것**이다.

**둘째, readOnly는 새 트랜잭션에만 효과가 있다.** 바깥이 이미 `readOnly=false`로 열려 있고 안쪽 메서드가 기본 전파(`REQUIRED`)로 참여하면, 같은 물리 트랜잭션을 재사용하므로 안쪽의 `readOnly=true`는 무시된다. FlushMode는 AUTO 그대로다. 상위 서비스가 쓰기 트랜잭션을 열고 하위 readOnly 메서드를 호출하는 계층 구조라면, 그 readOnly는 적용되지 않는다고 봐야 한다.

## flush가 SQL을 내보낼 때 — 순서와 예외

flush 시점을 알았으니, 막상 내보내는 그 순간으로 들어가 보자. 두 가지를 알아야 한다. 변경이 **무슨 순서로** 나가는가, 그리고 이 "변경 → flush → DB"라는 리듬을 **따르지 않는 예외**는 무엇인가.

### 정해진 순서로 나간다

flush는 변경을 *작성한 순서대로* 내보내지 않는다. 참조 무결성을 지키려고 **고정된 타입 순서**로 정렬해 실행한다.

```
(1) orphanRemoval 삭제
(2) 엔티티 INSERT
(3) 컬렉션 삭제 / 갱신
(4) 엔티티 UPDATE
(5) 컬렉션 INSERT
(6) 엔티티 DELETE      ← 항상 마지막
```

핵심은 **INSERT가 UPDATE보다, UPDATE가 DELETE보다 먼저**이고, **DELETE가 가장 마지막**이라는 점이다. 이 순서를 모르면 직접 짠 코드와 실제 SQL 순서가 어긋나 사고가 난다.

**이 순서를 모르고 가장 자주 당하는 게 "같은 키로 삭제 후 재삽입"이다.** 글로만 보면 드문 경우 같지만 실무에서는 꽤 자주 만난다. "기존 걸 지우고 새로 채워 넣는" 형태의 갱신 로직이 흔하기 때문이다. 자식 목록을 통째로 갈아끼우거나, 매핑 테이블의 행을 다시 구성하거나, 유니크 키를 가진 레코드를 새 값으로 교체하는 코드가 전부 여기에 해당한다.

같은 트랜잭션에서 같은 unique 키로 `delete(old)` → `save(new)`를 하면, 코드를 아무리 "지우고 → 넣고" 순서로 써도 flush 시에는 INSERT가 DELETE보다 먼저 나간다.

```
delete(old)   // 의도: 먼저 지우고
save(new)     // 그 다음 같은 키로 새로 넣기
   │
   ▼  flush (커밋 직전 or 쿼리 직전)
   ├─ (2) INSERT new   ← 먼저 실행됨 → 기존 row가 아직 살아 있어 UNIQUE 충돌!
   └─ (6) DELETE old   ← 이건 그 뒤에야 실행
```

이게 디버깅하기 까다롭다. 코드만 보면 분명 지우고 넣는 순서라서, `Duplicate entry` 예외가 왜 나는지 한눈에 들어오지 않는다. 해결은 둘 중 하나다. 같은 row를 지웠다 다시 만들지 말고 **기존 행을 찾아 UPDATE로 처리**하거나, 정말 지우고 다시 넣어야 한다면 중간에 `em.flush()`를 끼워 DELETE를 먼저 DB에 확정한 뒤 INSERT가 나가게 한다.

또 하나 알아 둘 것. **제약 위반(unique·FK·NOT NULL)은 flush 시점에 터진다.** MySQL/InnoDB는 즉시 제약(immediate)이 기본이라, 위반은 관련 INSERT/UPDATE가 DB로 전송되는 그 순간에 발생한다. 그래서 스택트레이스가 가리키는 라인을 곧이곧대로 믿으면 안 된다. `flush()`를 직접 부르지 않아도 커밋 직전·쿼리 직전 자동 flush가 있으므로, "단순 조회 한 줄"이나 "commit"에서 난 것처럼 보이는 제약 위반은 사실 *그 직전에 영속화한 엔티티*가 원인인 경우가 많다.

### 예외 1 — IDENTITY는 persist 즉시 INSERT한다

"INSERT/UPDATE는 flush까지 지연된다"는 대원칙에는 결정적 예외가 있다. MySQL에서 거의 항상 쓰는 `IDENTITY` 전략이다.

```java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;

em.persist(order);   // ← IDENTITY면 이 순간 즉시 INSERT 실행!
```

영속성 컨텍스트는 엔티티를 **PK를 키로** 관리한다. 그런데 IDENTITY는 PK를 DB가 INSERT 시점에 채번한다(`AUTO_INCREMENT`). Hibernate 입장에서는 키가 없으면 엔티티를 캐시에 등록할 수조차 없다. 그래서 `persist()` 호출 즉시 INSERT를 실행해 키를 받아온 뒤에야 영속화한다.

여기서 두 가지를 구분해야 한다.

- **이 즉시 INSERT는 flush가 아니다.** 그 엔티티 한 건의 INSERT만 단발로 실행될 뿐, 다른 dirty 엔티티의 UPDATE가 함께 나가지는 않는다. 전체 flush와는 다르다.
- **트랜잭션 안이므로 롤백되면 함께 취소된다.** 즉시 INSERT가 됐다고 "영구 반영"은 아니다. `persist` = 영구 저장이 아니다.

대가도 있다. IDENTITY는 INSERT를 모을 수 없으니 **JDBC batch INSERT가 비활성화**된다. 사실 batch INSERT는 `hibernate.jdbc.batch_size`만으로 켜지지도 않는다. 같은 SQL이 연속으로 쌓여야 묶이는데(중간에 다른 SQL이 끼면 끊긴다), IDENTITY는 매 INSERT마다 키를 받아와야 해서 애초에 batch를 만들지 못한다. 그래서 `saveAll()`로 수천 건을 넣어도 엔티티 수만큼 개별 INSERT가 즉시 나간다. `rewriteBatchedStatements=true`를 켜도 소용없다. 이 옵션은 *이미 형성된 batch*를 multi-row INSERT로 재작성하는 건데, IDENTITY는 batch 자체를 못 만들기 때문이다. 진짜 대량 INSERT가 필요하면 JdbcTemplate으로 직접 multi-row INSERT를 짜는 식으로 우회한다. (`SEQUENCE` 전략은 INSERT 전에 식별자를 미리 확보할 수 있어 batch가 가능하지만, MySQL은 네이티브 시퀀스가 없어 보통 IDENTITY를 쓸 수밖에 없다.)

### 예외 2 — @Modifying 벌크 연산은 컨텍스트를 우회한다

지금까지는 전부 변경 감지 기반 UPDATE였다. JPQL/Native **벌크 연산**은 동작 원리가 정반대다. 영속성 컨텍스트를 거치지 않고 DB에 직접, 즉시 SQL을 실행한다.

```java
@Modifying
@Query("UPDATE Order o SET o.status = :status WHERE o.memberId = :memberId")
int bulkUpdateStatus(@Param("status") OrderStatus status, @Param("memberId") Long memberId);
```

| 구분 | 변경 감지 UPDATE | 벌크 UPDATE(@Modifying) |
|------|-----------------|------------------------|
| 실행 시점 | flush 시점 | **호출 즉시**(executeUpdate) |
| 대상 | 영속 엔티티 1건씩 | WHERE에 맞는 **DB의 모든 행** |
| 영속성 컨텍스트 | 거침 | **우회**(1차 캐시 갱신 안 됨) |
| `@Version` / 콜백 | 동작 | **동작 안 함** |

문제는 1차 캐시 불일치다. 벌크 연산은 DB만 바꾸고 캐시는 그대로다. 더 위험한 건, 같은 트랜잭션에 dirty 상태로 남아 있던 옛 값 엔티티가 커밋 시 flush되면서 방금 벌크로 바꾼 값을 도로 덮어쓸 수 있다는 점이다. 그래서 보통 두 옵션을 함께 쓴다.

```java
@Modifying(flushAutomatically = true, clearAutomatically = true)
@Query("UPDATE Order o SET o.status = 'CLOSED' WHERE o.id = :id")
int closeOrder(@Param("id") Long id);
```

- **`flushAutomatically = true`** (기본 false): 벌크 쿼리 실행 *전*에 flush — 앞서 변경한 dirty 엔티티가 묻히지 않게.
- **`clearAutomatically = true`** (기본 false): 실행 *후*에 clear — 이후 조회가 옛 캐시 대신 DB를 읽게.

둘은 거의 세트다. `clearAutomatically`만 켜면 같은 트랜잭션의 아직 flush 안 된 다른 변경까지 폐기되어 유실된다(바로 다음에 볼 clear 함정과 같은 원리다). 둘 중 하나만 켜면 데이터 유실 또는 stale read, 둘 중 하나를 맞는다.

### flush의 짝, clear — 대량 처리에서

벌크 연산의 `clearAutomatically`에서 봤듯, clear는 flush와 짝으로 움직인다. 이 짝이 가장 많이 쓰이는 곳이 대량 처리다.

영속성 컨텍스트에 엔티티가 수만 건 쌓이면 메모리가 불어나고, flush 때마다 그 모든 엔티티를 스냅샷과 비교하느라 변경 감지 비용도 같이 커진다. 결국 OOM으로 이어진다. 그래서 일정 단위로 `flush()` 후 `clear()`로 캐시를 비운다.

```java
@Transactional
public void bulkSave(List<Order> orders) {
    int batchSize = 100;   // hibernate.jdbc.batch_size와 맞춤
    for (int i = 0; i < orders.size(); i++) {
        em.persist(orders.get(i));
        if (i > 0 && i % batchSize == 0) {
            em.flush();   // 쌓인 변경을 DB로 내보내고
            em.clear();   // 1차 캐시를 비워 메모리 회수
        }
    }
}
```

여기서 **순서가 절대적으로 중요하다.** clear는 1차 캐시뿐 아니라 **아직 flush되지 않은 변경(ActionQueue)까지 통째로 버린다.** `FlushMode.AUTO`라도 clear가 flush를 트리거하지는 않는다. 그래서 변경 후 flush 없이 clear하면 그 변경이 그대로 증발한다. 정석은 **`flush()` 먼저 → `clear()`** 다. clear 이후 이전 엔티티는 전부 detached가 되므로, 이어서 수정하려면 다시 조회하거나 merge해야 한다는 것도 같이 기억해 둔다.

## 실전: flush 관찰과 디버깅

원리를 알았으면 실제로 눈으로 확인할 수 있어야 한다. flush의 가장 큰 함정은 **코드에 보이지 않는다**는 점이다. 자동으로 일어나니, 무엇이 언제 몇 번 나갔는지를 관찰 가능하게 만들어야 한다.

### flush를 눈으로 관찰하기

먼저 SQL 로그. 자주 쓰는 두 설정은 동작이 다르다.

| 설정 | 출력 경로 | 특징 |
|------|----------|------|
| `spring.jpa.show-sql=true` | `System.out` 직접 출력 | 로깅 프레임워크를 안 거침. 운영 금지 |
| `logging.level.org.hibernate.SQL=DEBUG` | SLF4J 로거 | 레벨·포맷 제어 가능. **권장** |

SQL 로그만으로는 `where id=?`의 `?`에 뭐가 들어갔는지 안 보인다. 바인딩 값까지 보려면 로거를 하나 더 켠다. 여기서 버전 함정이 있다. Hibernate 5의 `org.hibernate.type.descriptor.sql`은 **Hibernate 6에서 동작하지 않는다.** 패키지가 바뀌었다.

```yaml
# application-local.yml — flush로 나가는 SQL과 바인딩 값을 모두 본다
logging:
  level:
    org.hibernate.SQL: DEBUG              # 어떤 SQL이 나갔는가
    org.hibernate.orm.jdbc.bind: TRACE   # ? 자리에 들어간 값 (Hibernate 6)
```

로그는 "무엇이 나갔는가"를 보여주지만 "몇 번 flush됐는가"는 세기 어렵다. 횟수를 정확히 단언하려면 Hibernate `Statistics`를 쓴다. 테스트에서 의도치 않은 flush나 N+1을 **수치로 검증**할 수 있어, SQL 로그를 눈으로 세는 것보다 신뢰도가 높다.

```java
@Test
void persist_then_flush_emitsExactlyOneInsert() {
    Statistics stats = em.getEntityManagerFactory()
            .unwrap(SessionFactory.class).getStatistics();
    stats.setStatisticsEnabled(true);
    stats.clear();   // 시작점 리셋 (안 하면 이전 작업 카운트가 섞인다)

    em.persist(Order.of("좋은 주문"));   // 아직 1차 캐시에만
    em.flush();                          // 여기서 INSERT 1건 flush

    assertThat(stats.getFlushCount()).isEqualTo(1);
    assertThat(stats.getEntityInsertCount()).isEqualTo(1);
}
```

`generate_statistics`는 약간의 오버헤드가 있으니 운영 상시 활성화는 피하고 디버깅·테스트에 국한해 쓴다. 한편 운영에서 *값이 채워진 완성 SQL*을 한 줄로 보고 싶다면 p6spy나 datasource-proxy로 JDBC 레이어를 가로채는 방법이 있다. 다만 batch가 묶이면 로그 줄 수와 실제 row 수가 1:1이 아닐 수 있으니, 정확한 건수는 `Statistics`로 세는 편이 안전하다.

### 변경이 반영 안 될 때 — 먼저 점검할 세 가지

flush를 이해하고 나면, 들어가며에서 말한 "분명히 바꿨는데 반영이 안 됨" 현상을 체계적으로 디버깅할 수 있다. 원인을 하나씩 좁히기 전에, 다음 세 가지를 먼저 떠올리면 길을 잃지 않는다.

> 1. 변경 감지는 **managed(영속) 상태** 엔티티에만 동작한다.
> 2. flush는 **트랜잭션 커밋 / JPQL 실행 직전(AUTO) / 명시적 호출** 시점에 일어난다.
> 3. `@Modifying` 벌크 쿼리는 영속성 컨텍스트를 **우회**하므로 1차 캐시와 어긋날 수 있다.

"setter를 호출했는데 UPDATE가 안 나간다"의 원인은 대부분 이 표 안에 있다.

| 원인 | 확인 | 해결 |
|------|------|------|
| `@Transactional`이 없다 | 변경하는 메서드에 쓰기 트랜잭션이 있는가? | 변경이 일어나는 서비스 메서드에 `@Transactional` 부여 |
| 준영속(detached) 엔티티 | 이 트랜잭션에서 조회한 객체인가? 다른 요청·`clear()` 이후의 객체는 detached | 현재 트랜잭션에서 다시 조회한 managed 인스턴스에 변경 적용 |
| `readOnly = true` | 메서드 또는 상위 트랜잭션이 readOnly인가? | 쓰기 메서드는 readOnly 제거 또는 별도 쓰기 트랜잭션 분리 |
| self-invocation | 같은 클래스의 `this.method()`로 `@Transactional` 호출? 프록시를 안 거쳐 트랜잭션이 안 걸림 | 별도 빈으로 분리해 주입받아 호출 |
| 값이 실제로 동일 | setter에 넣은 값이 기존과 같은가? 변경 감지는 다를 때만 UPDATE 생성 | 의도된 동작이면 정상 |
| flush 전에 `clear()`로 폐기 | 변경 후 같은 트랜잭션에서 clear가 끼어들지 않았나? | clear 전에 `flush()` 또는 clear 위치 재배치 |

특히 OSIV(Spring Boot 기본 `true`) 환경에서 헷갈리기 쉽다. OSIV가 켜져 있으면 영속성 컨텍스트가 컨트롤러·뷰까지 열려 있어 LAZY 로딩이 트랜잭션 밖에서도 동작한다. 그래서 "조회는 되니까 트랜잭션 안에 있겠지"라고 착각한다. 하지만 **OSIV가 열어 주는 건 읽기용 컨텍스트일 뿐, flush를 커밋하는 쓰기 트랜잭션이 아니다.** 트랜잭션 밖에서 한 setter 변경은 OSIV 컨텍스트가 닫힐 때 flush 없이 버려진다.

1분짜리 진단법이 있다. 변경 직후 `em.flush()`를 임시로 한 줄 넣고 SQL 로그를 본다. UPDATE가 나오면 원래 코드의 트랜잭션 경계 문제(트랜잭션 없음·readOnly·self-invocation)고, flush를 넣어도 안 나오면 엔티티가 detached이거나 값이 동일한 것이다. 원인을 가른 뒤 임시 flush는 지운다.

## 마치며

flush 하나만 정확히 잡아도 JPA 쓰기 동작의 대부분이 설명된다. 한 문장으로 줄이면 이렇다.

> 영속성 컨텍스트가 변경을 모아 두고, **flush**가 DB로 내보내고, **clear**가 비우고, **commit**이 확정한다. 단 *IDENTITY INSERT*와 *벌크 연산(@Modifying)* 은 이 리듬을 벗어난다.

UPDATE가 나간 것도, 안 나간 것도, 엉뚱한 라인에서 제약 위반이 터진 것도 결국 같은 질문으로 돌아간다. "지금 이 엔티티는 managed인가, 그리고 flush는 언제 일어나는가." 이 두 가지를 먼저 떠올리는 습관이 들면, JPA의 쓰기 동작이 더 이상 마법처럼 보이지 않는다.
