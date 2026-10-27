---
title: "Hibernate JDBC 배치는 어떻게 동작할까?"
slug: "hibernate-jdbc-batching"
date: 2026-10-21
draft: false
categories:
    - Backend
tags:
    - jpa
    - hibernate
    - jdbc
---

Hibernate의 JDBC 배치는 INSERT·UPDATE·DELETE 같은 쓰기 작업을 모아 JDBC 드라이버에 묶어서 실행하도록 요청하는 기능입니다. 같은 SQL에 서로 다른 값을 넣어 실행할 작업이 많을 때 DB와 통신하는 횟수를 줄일 수 있습니다.

Hibernate 6.6에서 `@DynamicUpdate`를 붙이지 않은 `Member` 엔티티 45개의 이름을 수정한다고 가정하겠습니다. 엔티티는 하나의 테이블에 매핑되어 있고, 기본 갱신 SQL은 다음과 같습니다.

```sql
UPDATE Member SET email = ?, name = ? WHERE id = ?;
```

물음표 자리에 회원별로 현재 이메일·이름·ID를 넣습니다. 회원별로 한 행씩 갱신하는 작업은 45개이고, JDBC 배치는 이 작업들의 실행 요청을 묶습니다.

## 배치 크기 20은 무슨 뜻일까?

`hibernate.jdbc.batch_size`는 한 배치에 모아서 실행할 작업의 최대 개수를 정합니다. JDBC 배치는 기본적으로 비활성화되어 있습니다. 여기서는 여러 작업을 묶도록 배치 크기를 20으로 설정합니다. Spring Boot에서는 `application.properties`에 다음과 같이 설정합니다.

```properties
spring.jpa.properties.hibernate.jdbc.batch_size=20
```

같은 SQL의 갱신 작업 45개를 연속으로 묶을 수 있다면, 20개·20개·5개로 나누어 실행합니다. 20개가 다 모여야만 실행할 수 있는 것은 아니므로, 작업이 끝날 때 남은 5개도 실행합니다.

20건마다 커밋하는 설정은 아닙니다. 45건을 하나의 트랜잭션에서 수정한다면, 배치를 나누어 실행해도 커밋은 그 트랜잭션이 성공적으로 끝날 때 이루어집니다.

## flush에서 배치로 실행되기까지

일반적인 영속 엔티티 수정은 flush에서 변경을 감지해 갱신 작업을 큐에 등록한 뒤, 큐의 작업을 실행하는 순서로 진행됩니다. JDBC 배치는 이 실행 단계에서 조건이 맞는 작업을 묶습니다. 엔티티 하나의 변경을 감지했다고 그 자리에서 무조건 UPDATE를 실행하는 것은 아닙니다.

아래는 같은 SQL로 갱신할 작업을 묶는 단계를 JDBC 코드로 단순화한 예시입니다. 실제 Hibernate 소스를 옮긴 것은 아닙니다. `changedMembers`에는 수정할 회원 45명이 들어 있고, `connection`은 이미 시작된 트랜잭션의 연결이라고 가정합니다.

```java
int batchSize = 20;
int pending = 0;
String sql = "UPDATE Member SET email = ?, name = ? WHERE id = ?";

try (PreparedStatement statement = connection.prepareStatement(sql)) {
    for (Member member : changedMembers) {
        statement.setString(1, member.getEmail());
        statement.setString(2, member.getName());
        statement.setLong(3, member.getId());
        statement.addBatch();
        pending++;

        if (pending == batchSize) {
            statement.executeBatch();
            statement.clearBatch();
            pending = 0;
        }
    }
    if (pending > 0) {
        statement.executeBatch();
    }
}
```

`setString()`과 `setLong()`은 SQL의 물음표 자리에 값을 넣고, `addBatch()`는 그 값들로 실행할 작업을 배치에 추가합니다. `executeBatch()`가 모아 둔 작업의 실행을 요청합니다. 루프 뒤의 `if`가 마지막에 남은 5건까지 실행하는 부분입니다.

배치를 쓰면 드라이버가 여러 갱신을 묶어 전송할 수 있어 통신 비용을 줄일 여지가 생깁니다. 다만 실제 전송 방식과 통신 횟수는 JDBC 드라이버와 설정에 따라 달라집니다.

이 이점을 얻으려면 같은 SQL로 실행할 작업이 충분히 모여야 합니다. 회원 하나를 수정할 때마다 flush하면 배치 크기를 20으로 설정해도 한 건씩 실행하게 됩니다. 서로 다른 SQL이 섞이면 묶음이 작아질 수 있고, Hibernate 6.6의 일반적인 `@DynamicUpdate` 갱신 경로는 JDBC 배치에서 제외됩니다. 적용 효과는 같은 데이터와 수정 건수로 배치를 끈 경우와 크기를 20으로 설정한 경우의 처리 시간을 비교해 확인할 수 있습니다.
