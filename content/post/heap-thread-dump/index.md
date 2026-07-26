---
title: "죽는 장애와 멈추는 장애 — 힙 덤프·스레드 덤프 실전 가이드"
slug: "heap-thread-dump"
date: 2026-07-26
draft: false
categories:
    - Backend
tags:
    - java
    - jvm
    - heap-dump
    - thread-dump
    - troubleshooting
    - oom
    - fargate
---

## 들어가며

새벽에 서버가 `OutOfMemoryError`로 죽었다고 하자. ECS는 충실하게 새 컨테이너를 띄웠고, 아침에 확인한 서버는 멀쩡히 돌고 있다. 메트릭 그래프에는 메모리가 치솟다가 뚝 떨어진 자국만 남아 있다. 무엇이 힙을 채웠는지는 그래프가 말해주지 않는다. 증거는 죽은 컨테이너와 함께 사라졌다.

이런 순간을 위해 JVM은 두 종류의 스냅샷을 남길 수 있다. 힙 덤프(heap dump)와 스레드 덤프(thread dump)다. 이 글에서는 서버 장애를 크게 **죽는 장애**와 **멈추는 장애**로 나누고, 상황마다 무엇을 어떤 도구로 떠서 어떻게 읽는지 정리한다. `jmap`, `jstack` 같은 도구 사용법을 순서대로 나열하는 대신, 장애가 닥쳤을 때 어느 도구부터 집어야 하는지가 바로 보이도록 증상을 기준으로 묶었다.

힙 덤프 쪽은 개념 정리에 더해, Fargate 환경에서 OOM 발생 시 덤프를 자동으로 수집·반출하는 파이프라인 예제까지 다룬다. 스레드 덤프가 다루는 데드락이나 풀 고갈은 예고 없이 오는 장애라, 닥쳤을 때 바로 쓸 수 있도록 뜨는 법부터 읽는 법까지 순서대로 정리한다.

기준 환경은 Java 21(HotSpot), Spring Boot, ECS Fargate다. 컨테이너 관련 내용을 빼면 대부분 일반적인 JVM 환경에 그대로 적용된다.

## 힙 덤프와 스레드 덤프, 무엇이 다른가

힙 덤프는 그 순간 힙에 있는 모든 객체와 참조 관계를 통째로 파일에 쓴 것이다. "메모리에 무엇이 들어 있는가"에 답하는 자료고, 크기가 대략 힙 사용량만큼 나오는 수 GB짜리 바이너리 파일이다.

스레드 덤프는 그 순간 JVM 안의 모든 스레드가 어떤 상태로 어떤 코드를 실행 중인지 콜 스택으로 나열한 텍스트다. "모두가 지금 무엇을 하고 있는가"에 답하는 자료고, 크기는 수백 KB 수준이다.

찍는 비용도 크게 다르다. 스레드 덤프는 세이프포인트(safepoint)에 스레드를 잠깐 모으는 정도라 수십 ms면 끝난다. 힙 덤프는 힙 전체를 훑어 디스크에 쓰는 동안 애플리케이션이 완전히 멈추는 STW(stop-the-world)를 동반하고, 수 GB 힙이면 수 초에서 수십 초까지 걸린다. 스레드 덤프는 운영 중에 부담 없이 떠도 되지만, 힙 덤프는 그렇지 않다.

둘 중 무엇을 떠야 하는지는 증상이 정한다.

| 증상 | 프로세스 상태 | 떠야 할 것 |
|------|--------------|-----------|
| `OutOfMemoryError`로 죽었다 / 죽는다 | 죽음 | 힙 덤프 (자동화 필수) |
| 메모리가 우상향하며 내려오지 않는다 | 살아 있음 | 힙 덤프 |
| 프로세스는 살아 있는데 응답이 없다 | 살아 있음 | 스레드 덤프 |
| CPU가 100%에 고정됐다 | 살아 있음 | 스레드 덤프 + `top -H` |
| 스레드풀·커넥션풀 고갈이 의심된다 | 살아 있음 | 스레드 덤프 |

거칠게 요약하면 **죽는 장애는 힙 덤프, 멈추는 장애는 스레드 덤프**다. 이 매핑이 이 글의 지도이고, 아래에서 순서대로 다룬다.

## 죽는 장애: 힙 덤프

### 언제 뜨는가

첫 번째는 OOM이 이미 발생한 경우다. 이때의 힙 덤프는 부검이다. 죽는 순간의 힙에는 범인이 그대로 담겨 있다.

두 번째는 메모리 누수가 의심될 때다. 주의할 점은 "메모리 사용률이 높다"는 것만으로는 신호가 아니라는 것이다. JVM은 원래 힙을 채워 쓰고 GC로 비우기를 반복한다. 봐야 할 것은 Full GC 직후의 바닥이다. 회수가 끝난 뒤에도 남는 양이 계단식으로 계속 올라가면 그때가 누수다.

세 번째는 특정 작업 직후 메모리가 급증하는 경우다. 대용량 엑셀 다운로드를 실행할 때마다, 혹은 특정 배치가 도는 시간대마다 메모리가 뛴다면 용의자가 이미 좁혀진 상태다. 이렇게 재현 조건을 알고 있다면 운영에서 OOM을 기다릴 것 없이, 스테이징에서 그 작업을 돌린 직후 수동으로 덤프를 떠서 실제로 무엇이 얼마나 적재되는지 확인하면 된다.

### 어떻게 뜨는가

살아 있는 프로세스에서는 `jcmd`로 뜬다. `jcmd`는 JDK에 함께 설치되는 진단 명령 도구다. 실행 중인 JVM 프로세스에 붙어서 힙 덤프, 스레드 덤프, GC 실행, VM 플래그 조회 같은 진단 명령을 보낼 수 있는데, 예전에 `jmap`·`jstack`처럼 기능별로 흩어져 있던 도구들을 하나로 모은 후속이라 지금은 `jcmd` 하나만 기억하면 된다.

```bash
# 살아 있는 객체만 (덤프 전에 full GC를 한 번 돌린다)
jcmd <pid> GC.heap_dump /tmp/heap.hprof

# 도달 불가능한 객체까지 포함
jcmd <pid> GC.heap_dump -all /tmp/heap.hprof

# 구형 환경이라면 jmap
jmap -dump:live,format=b,file=/tmp/heap.hprof <pid>
```

기본 동작은 덤프 직전에 full GC를 돌려 살아 있는 객체만 남기는 것이다. GC를 돌려 버리면 증거가 사라지는 것 아닌가 싶을 수 있지만 오히려 반대다. 메모리 문제의 대부분은 GC가 치울 수 있는 객체가 많아서가 아니라, 어딘가에서 참조를 쥐고 있어 GC가 치우지 **못하는** 객체가 쌓여서 생긴다. 그런 객체는 full GC를 돌려도 그대로 남는다. 회수될 쓰레기가 미리 치워진 만큼 덤프 파일은 작아지고, 남는 것은 전부 분석 대상이니 누수 분석에는 기본 동작으로 충분하다. 반대로 GC 대상인데 아직 안 치워진 것까지 보고 싶으면 `-all`을 쓴다. 참고로 `jcmd`는 JVM과 같은 사용자로 실행해야 붙는다.

앞서 말했듯 힙 덤프는 STW를 동반한다. 운영 트래픽을 받는 인스턴스라면 로드밸런서에서 뺀 뒤에 뜨는 것이 안전하다. 같은 이유로 "주기적으로 힙 덤프를 떠서 보관한다" 같은 예방책은 성립하지 않는다.

그런데 더 근본적인 문제가 있다. 힙 덤프가 가장 필요한 순간은 OOM이 터지는 바로 그 순간인데, 그 순간에 명령을 칠 사람은 없다. 그래서 자동화 옵션이 있다.

```
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/tmp/heap_dump.hprof
```

`OutOfMemoryError`가 처음 던져질 때 JVM이 스스로 힙 덤프를 지정 경로에 쓴다. 평상시 오버헤드는 없고, 첫 OOM에서 한 번만 동작한다. 켜지 않을 이유가 없는 옵션이다.

### 컨테이너에서는 덤프가 컨테이너와 함께 사라진다

EC2에 직접 띄운 JVM이라면 여기까지로 충분하다. 디스크는 인스턴스와 함께 남아 있으니, 파일을 내려받아 분석하면 된다.

컨테이너는 다르다. Fargate에서 태스크가 죽고 교체되면 ephemeral storage도 함께 사라진다. `/tmp`에 곱게 쓰인 `heap_dump.hprof`는 아무도 읽기 전에 증발한다. 옵션 두 줄로 끝나지 않고, "뜨고 → 밖으로 반출하고 → 죽는" 파이프라인이 필요한 이유다.

파이프라인의 뼈대는 앞의 두 옵션에 두 개를 더 얹는 것이다.

```
-XX:OnOutOfMemoryError="/bin/sh ./handleOOM.sh %p"
-XX:+ExitOnOutOfMemoryError
```

`OnOutOfMemoryError`는 OOM이 던져지는 순간 JVM이 지정된 명령을 실행하게 하는 훅이다. 여기에 덤프 파일을 외부 저장소로 올리는 스크립트를 걸어 두면 반출까지 자동화된다. OOM이 터지면 이 순서로 흘러간다.

1. JVM이 지정된 경로에 힙 덤프를 쓴다 (`HeapDumpOnOutOfMemoryError`)
2. 훅 스크립트가 실행되어 덤프를 외부 저장소로 올린다 (`OnOutOfMemoryError`)
3. 스크립트가 끝나면 JVM이 종료된다 (`ExitOnOutOfMemoryError`)
4. 오케스트레이터가 죽은 컨테이너를 새 컨테이너로 교체한다

옵션 하나씩 이유를 짚어 본다.

`ExitOnOutOfMemoryError`를 왜 켜는가. OOM이 났다고 JVM이 항상 죽는 것은 아니다. `OutOfMemoryError`는 스레드 하나에서 던져지는 예외라서, 그 스레드만 죽고 나머지는 절뚝이며 계속 도는 경우가 있다. 메모리가 바닥난 프로세스가 어중간하게 살아서 트래픽을 계속 받는 것보다는, 확실하게 죽고 오케스트레이터가 새 컨테이너로 교체하게 하는 편이 낫다. 덧붙이면 이 종료에 graceful shutdown은 없다. SIGTERM을 받은 배포 시처럼 셧다운 훅이 돌면서 진행 중인 요청을 마무리하는 경로가 아니라 즉시 종료다. 진행 중이던 요청은 유실되지만, 힙이 바닥난 프로세스가 그 요청들을 정상적으로 마무리했을 가능성도 어차피 낮다. 장애 시의 종료는 배포 시의 종료와 다르게 취급하는 것이 맞다.

업로드를 JVM이 아니라 외부 스크립트에 맡기는 것도 요점이다. 힙이 바닥난 JVM 안에서는 업로드용 SDK를 부를 여력이 없을 수 있다. 이 스크립트는 사이드카 같은 별도 컨테이너가 아니다. OOM이 나는 순간 JVM이 같은 컨테이너 안에 자식 프로세스로 셸을 새로 띄우는 것이다. 이 셸은 JVM 바깥의 별개 OS 프로세스라서 자바 힙이 바닥났어도 영향을 받지 않는다. 가득 찬 것은 JVM의 힙이지 컨테이너의 메모리가 아니기 때문이다. 힙 최대치를 컨테이너 메모리보다 낮게 잡아 두면, 남는 몫에서 메타스페이스·스레드 스택과 함께 이런 응급 프로세스가 돌 여유가 나온다.

여기까지가 어느 환경에나 통하는 골격이다. 아래 토글에는 Fargate + S3 기준의 세팅 예제 전체를 담았다. ECS가 아니어도 "훅에서 외부 저장소로 반출"이라는 구조는 같으니, 구체적인 스크립트가 필요할 때 펼쳐 보면 된다.

<details>
<summary>세팅 예제 — Fargate + S3 반출 파이프라인 (runApp.sh, handleOOM.sh)</summary>

컨테이너의 ENTRYPOINT인 `runApp.sh`는 이렇게 생겼다. 모니터링 에이전트 등 이 글과 무관한 옵션은 생략했다.

```sh
#!/bin/sh

exec java \
  -XX:InitialRAMPercentage=60.0 \
  -XX:MaxRAMPercentage=60.0 \
  -XX:+HeapDumpOnOutOfMemoryError \
  -XX:HeapDumpPath="/tmp/heap_dump.hprof" \
  -XX:OnOutOfMemoryError="/bin/sh ./handleOOM.sh %p" \
  -XX:+ExitOnOutOfMemoryError \
  -jar /app.jar
```

`OnOutOfMemoryError`에 걸어 둔 `handleOOM.sh`가 반출을 맡는다.

```sh
#!/bin/sh

TIMESTAMP=$(date +%F_%T)
HEAP_DUMP_FILENAME=${TIMESTAMP}_${SPRING_PROFILE}.hprof
S3_PATH="s3://$HEAP_DUMP_BUCKET/$HEAP_DUMP_FILENAME"

curl -X POST -H "Content-Type: application/json" \
  -d "{\"text\":\"OOM occurred! - heap dump upload STARTED - $S3_PATH\"}" "$NOTIFY_WEBHOOK_URL"

aws s3 mv /tmp/heap_dump.hprof "$S3_PATH"

curl -X POST -H "Content-Type: application/json" \
  -d "{\"text\":\"OOM occurred! - heap dump upload DONE - $S3_PATH\"}" "$NOTIFY_WEBHOOK_URL"
```

스크립트의 세부에도 각각 이유가 있다.

- **알림을 업로드 앞뒤로 두 번 보낸다** — 힙 크기만 한 파일은 업로드에 몇 분이 걸릴 수 있다. STARTED만 오고 DONE이 안 오면 업로드가 실패했다는 뜻이니, 알림 두 개가 그 자체로 파이프라인의 헬스체크가 된다. 부수 효과로 "OOM이 났다"는 사실 자체도 그래프보다 빨리 알게 된다.
- **파일명이 고정이다** — 컨테이너 생애에서 OOM은 한 번뿐이다. `ExitOnOutOfMemoryError`로 죽으니 같은 컨테이너에서 두 번째 덤프가 쓰일 일이 없고, 스크립트가 경로를 알아야 하므로 고정이 오히려 편하다. 파일 구분은 S3 키의 타임스탬프와 프로파일이 맡는다.
- **업로드 도구는 이미지에 있어야 한다** — 베이스 이미지(`eclipse-temurin:21-alpine`)에는 aws-cli가 없어서 Dockerfile에서 따로 설치했다.

파이프라인 바깥의 준비물도 있다.

- **디스크 여유**: 힙 최대치는 컨테이너 메모리 7GiB의 60%인 약 4.3GiB고, 덤프 파일도 대략 그만큼 나온다. Fargate ephemeral storage 기본 20GiB로 충분하지만, 힙을 키우면 이 계산도 다시 해야 한다.
- **쓰기 권한**: 대상 버킷에 대한 `s3:PutObject`가 task role에 있어야 한다.
- **버킷 통제**: 힙 덤프에는 그 순간 메모리에 있던 모든 것이 담긴다. 사용자 데이터, 토큰, 쿼리 파라미터까지 전부다. 버킷 접근은 좁게 통제하고, 수명주기 정책으로 오래된 덤프를 지운다.

</details>

### 어떻게 읽는가 — MAT

덤프를 손에 넣었으면 분석 도구에 올린다. 사실상의 표준은 Eclipse Memory Analyzer(MAT)다. 무료이고, 수 GB 덤프도 인덱싱해서 다룬다. 한 가지 준비가 필요한데, MAT 자신도 JVM 애플리케이션이라 분석 대상만 한 힙이 필요할 수 있다. 4GB 덤프가 안 열리면 `MemoryAnalyzer.ini`의 `-Xmx`를 올린다.

열자마자 제일 먼저 볼 것은 자동 생성되는 **Leak Suspects 리포트**다. 힙에서 큰 덩어리를 차지하는 객체 그룹과 참조 경로를 요약해 주는데, OOM 시점의 덤프라면 이 리포트만으로 원인이 드러나는 경우가 많다. OOM으로 죽은 힙에서는 범인이 이미 힙의 대부분을 차지하고 있기 때문이다. 힙 덤프 분석은 바늘 찾기가 아니라 "가장 큰 것 찾기"에 가깝다.

덤으로 알아 둘 사실 하나. 힙 덤프에는 각 스레드의 콜 스택과 스택 위의 지역 변수도 함께 담긴다. MAT의 Thread Overview 뷰를 열면 OOM 순간 어떤 스레드가 어떤 코드를 실행하며 어떤 객체를 쥐고 있었는지까지 보이므로, 사실상 스레드 덤프 한 장이 같이 들어 있는 셈이다. "이 거대한 리스트를 만들던 요청은 무엇이었나"를 추적할 때 특히 유용하다. 다만 한 장짜리 스냅샷이라, 시간의 흐름을 비교해야 하는 행·데드락 분석은 여전히 뒤에서 다룰 스레드 덤프의 영역이다.

직접 뒤질 때 필요한 개념은 두 개다. **shallow heap**은 객체 자신이 직접 차지하는 크기다. **retained heap**은 그 객체가 사라질 때 함께 해제될 메모리의 총량이다. 의미 있는 쪽은 retained다. `HashMap` 객체 자체는 수십 바이트지만, 그 맵만이 참조하는 엔트리가 수백만 개면 retained heap은 수 GB가 된다.

<details>
<summary>retained heap은 어떻게 계산되는가 — 참조 카운팅이 아니라 지배 관계다</summary>

"사라질 때 함께 해제될 총량"을 어떻게 미리 아는지 궁금할 수 있다. 참조 횟수를 세는 방식(reference counting)이 아니다. MAT는 덤프에 담긴 객체 그래프 전체를 놓고 **지배(dominance)** 관계를 계산한다. 정의는 이렇다. GC 루트에서 객체 B로 가는 **모든 경로**가 반드시 A를 지나면 "A가 B를 지배한다"고 한다. 이 정의가 곧 해제 조건과 일치한다. B로 가는 유일한 길목이 A이므로, A가 사라지면 B는 도달 불가능해져 함께 회수된다.

```
GC 루트 ── A ──┬── B ──┐
               │       ├── D
               └── C ──┘
```

위 그래프에서 D는 B와 C 양쪽에서 참조된다. B가 사라져도 C를 통한 길이 남으므로 B는 D를 지배하지 못하고, retained heap(B)에 D는 포함되지 않는다. 반면 GC 루트에서 D로 가는 모든 경로는 A를 지나므로 A는 D를 지배하고, retained heap(A) = A + B + C + D가 된다.

MAT는 덤프를 처음 열 때 이 지배 관계를 그래프 전체에 대해 계산해서 인덱스 파일로 저장해 둔다. 큰 덤프를 처음 열 때 인덱싱이 한참 걸리는 이유이자, 한 번 열린 덤프의 탐색이 빠른 이유다. 정리하면 retained heap은 "그 객체가 지배하는 모든 객체의 shallow heap 합"이다.

</details>

그래서 주 무기는 retained heap 기준으로 정렬된 **dominator tree**다. 힙의 모든 객체가 retained heap 내림차순으로 나오는데, 문제가 있는 힙일수록 최상위 몇 개가 전체의 수십 %를 차지하는 기형적인 모양이 바로 보인다. 트리를 펼치면 그 덩어리가 안쪽으로 무엇을 쥐고 있는지도 계층으로 따라갈 수 있다. `HashMap` → 엔트리 배열 → 개별 엔트리 → 값 객체 순으로 내려가며 "수백만 개의 무엇"인지 확인하는 식이다.

큰 객체를 찾았으면 다음 질문은 "왜 GC가 못 치우는가"다. 해당 객체를 우클릭해 **Path to GC Roots** → exclude all phantom/weak/soft references를 연다. weak 계열 참조는 GC가 필요하면 알아서 끊을 수 있으므로 용의선상에서 제외하는 것이다. 결과로 그 객체에서 GC 루트(스레드 스택, static 필드 등)까지 이어지는 강한 참조 사슬이 나온다. 예를 들어 `SomeService(스프링 빈) → cache(HashMap) → table → Entry → 문제의 객체`라는 사슬이 나왔다면, 끊었어야 할 참조는 cache에 넣기만 하고 빼지 않은 코드다. 이 사슬의 어느 고리를 끊을지가 곧 수정 방향이 된다.

자주 잡히는 용의자는 패턴이 정해져 있다.

- **static 컬렉션 누적** — 캐시 용도로 만든 static `Map`에 넣기만 하고 빼지 않는 패턴. 상한과 만료가 없는 캐시는 캐시가 아니라 누수다.
- **한 방 대량 조회** — `findAll()`이나 엑셀 다운로드가 수십만 행을 `List`로 한꺼번에 적재하는 패턴. dominator tree 최상단에 `ArrayList` 하나가 수 GB로 잡혀 있으면 이 경우다. 누수가 아니라 순간 부하라서, 그래프상 우상향 없이 갑자기 죽는 것이 특징이다.
- **ThreadLocal 미정리** — 스레드풀의 스레드는 요청이 끝나도 죽지 않는다. `remove()`를 빠뜨린 `ThreadLocal` 값은 워커 스레드 수만큼 쌓인 채 남는다.
- **비대해진 영속성 컨텍스트** — 배치 루프에서 엔티티를 계속 조회·저장하면서 `clear()`를 안 하면 1차 캐시가 전부 쥐고 있는다. 영속성 컨텍스트가 엔티티를 쥐는 방식은 [JPA flush 글](/p/jpa-flush/)에서 다뤘다.

## 멈추는 장애: 스레드 덤프

### 언제 뜨는가

프로세스는 살아 있다. 헬스체크도 (아직) 통과한다. 그런데 응답이 없거나, 특정 API만 타임아웃이 나거나, CPU가 100%에 붙어 있다. 죽어 버린 서버보다 어떤 의미에서 더 곤란한 이 상태가 스레드 덤프의 영역이다.

- 요청이 들어가는데 응답이 나오지 않는다 (행, hang)
- 스레드풀이나 커넥션풀 고갈이 의심된다 — 스레드 200개가 커넥션 21개 앞에서 모두 멈추는 상황이 실제로 벌어졌을 때, 그것을 눈으로 확인하는 도구가 스레드 덤프다
- CPU가 내려오지 않는다 — 무한 루프나 폭주 스레드 색출
- 데드락이 의심된다

APM이 있는데 왜 스레드 덤프인가 싶을 수 있다. 트레이스는 기본적으로 완료된 요청의 기록이다. 지금 멈춰서 끝나지 않는 요청은 트레이스로 아직 보이지 않거나, 타임아웃으로 잘린 조각만 보인다. 스레드 덤프는 완료를 기다리지 않고 "지금"을 직접 찍는다.

### 어떻게 뜨는가

```bash
jcmd <pid> Thread.print -l > /tmp/td_1.txt   # 권장
jstack -l <pid> > /tmp/td_1.txt              # 같은 결과
kill -3 <pid>                                # SIGQUIT: stdout으로 출력, 프로세스는 계속 돈다
```

`-l` 옵션은 `synchronized` 모니터에 더해 `ReentrantLock` 같은 `java.util.concurrent` 락 정보까지 담는다. 락이 얽힌 장애를 볼 때 필요하므로 습관적으로 붙이는 편이 낫다.

"응답이 없는 서버에서도 뜰 수 있나"라는 의문이 들 수 있는데, 된다. 응답이 없는 것은 워커 스레드들이 묶여 있는 것이지 JVM 프로세스가 죽은 것이 아니다. `jcmd`는 HTTP가 아니라 JVM에 직접 붙는 attach 통로를 쓰기 때문에 프로세스가 살아 있는 한 대부분 동작한다. 아주 드물게 JVM이 세이프포인트에 도달하지 못해 `jcmd`마저 응답하지 않는 경우가 있다. 세이프포인트는 GC나 덤프처럼 JVM이 전체를 멈추고 해야 하는 작업을 위해 모든 자바 스레드가 잠시 멈춰 서는 동기화 지점인데, 스레드 덤프도 일관된 스냅샷을 얻기 위해 이 지점에서 찍힌다. 그래서 어떤 스레드가 세이프포인트 진입에 협조하지 못하는 상태에 빠져 있으면 덤프 요청 자체가 하염없이 기다리게 된다. 이때는 최후의 수단으로 `jhsdb jstack --pid <pid>`로 강제로 뜰 수 있다.

중요한 원칙이 하나 있다. **한 장으로는 부족하다.** 덤프 한 장으로는 "멈춘 것"과 "느리게 움직이는 것"을 구분할 수 없다. 5초 간격으로 석 장을 찍고, 같은 스레드가 석 장 내내 같은 스택에 서 있으면 그때 멈춘 것이다.

```bash
for i in 1 2 3; do
  jcmd <pid> Thread.print -l > /tmp/td_$i.txt
  sleep 5
done
```

다만 "석 장 내내 같은 스택"이 항상 멈춤을 뜻하지는 않는다. 루프를 도는 스레드는 일하는 중에도 매번 같은 스택으로 찍힐 수 있기 때문인데, 이를 가려내는 방법은 아래 읽는 법에서 `cpu=` 필드와 함께 다룬다.

Java 21에서 가상 스레드(virtual thread)를 쓰고 있다면 주의할 점이 있다. `Thread.print`는 플랫폼 스레드만 보여준다. 가상 스레드까지 봐야 하면 `jcmd <pid> Thread.dump_to_file -format=json /tmp/threads.json`을 쓴다.

### Fargate 컨테이너에서 뜨는 법

Fargate에는 SSH가 없다. 대신 ECS Exec으로 컨테이너에 들어간다. 서비스에 `enableExecuteCommand`가 켜져 있고 task role에 SSM 권한이 있어야 하는데, 이것이 바로 "장애 나기 전에 뚫어 놔야 하는 길"이다.

```bash
aws ecs execute-command \
  --cluster <cluster> --task <task-id> --container app \
  --interactive --command "/bin/sh"
```

들어간 다음은 이미지가 어떻게 준비돼 있느냐에 따라 갈린다.

첫째, JDK 도구가 있는가. `eclipse-temurin`의 JDK 이미지에는 `jcmd`가 들어 있지만, JRE 슬림 이미지에는 없다. 둘째, JVM의 PID가 몇 번인가. 시작 스크립트가 `exec java`로 JVM을 실행하면 java가 PID 1이 되므로 `jcmd 1 Thread.print -l`로 바로 뜰 수 있다. `exec`는 원래 SIGTERM을 셸이 삼키지 않고 JVM에 직접 닿게 하려는 처리인데, 덤프 뜰 때도 같이 덕을 본다.

`jcmd`가 없는 이미지라면 `kill -3 1`이 차선책이다. `kill`이라는 이름 때문에 프로세스를 죽이는 것처럼 보이지만 그렇지 않다. `kill -3`은 SIGQUIT 시그널을 보내는 것이고, JVM은 SIGQUIT를 종료 신호가 아니라 "스레드 덤프를 찍어 달라"는 요청으로 처리하도록 핸들러를 등록해 둔다. 덤프를 찍은 뒤에도 프로세스는 그대로 계속 돈다. 대신 출력이 파일이 아니라 컨테이너 stdout으로 나가는데, Fargate에서 stdout은 로그 파이프라인으로 흘러간다. 우리 환경 기준으로는 FireLens를 거쳐 Datadog까지 간다. 즉 컨테이너에서 파일을 반출할 필요 없이 로그 뷰어에서 덤프를 볼 수 있다. 다만 로그 시스템이 덤프를 줄 단위 이벤트로 쪼개므로 눈으로 읽기에는 상당히 불편하다. 어디로 흘러가는지는 급해지기 전에 한 번 확인해 두는 것이 좋다.

### 어떻게 읽는가 — 상태 분포에서 패턴으로

덤프는 스레드별 블록의 나열이다. 블록 하나의 생김새부터 보면 이렇다.

```
"http-nio-80-exec-42" #123 daemon prio=5 os_prio=0 cpu=12.5ms elapsed=31.2s tid=0x0000ffff9c1b2000 nid=0x2f waiting on condition  [0x0000ffff8a3fe000]
   java.lang.Thread.State: TIMED_WAITING (parking)
	at jdk.internal.misc.Unsafe.park(java.base@21.0.5/Native Method)
	- parking to wait for  <0x00000006c02f9a10> (a java.util.concurrent.SynchronousQueue$TransferQueue)
	at java.util.concurrent.locks.LockSupport.parkNanos(java.base@21.0.5/LockSupport.java:269)
	at java.util.concurrent.SynchronousQueue.poll(java.base@21.0.5/SynchronousQueue.java:940)
	at com.zaxxer.hikari.util.ConcurrentBag.borrow(ConcurrentBag.java:151)
	at com.zaxxer.hikari.pool.HikariPool.getConnection(HikariPool.java:180)
	...
	at com.example.api.OrderService.getOrders(OrderService.java:42)
```

읽을 곳은 세 군데다. 스레드 이름(`http-nio-*`면 톰캣 워커), 상태(`TIMED_WAITING`), 그리고 스택이다. 스택은 위가 "지금 하는 일", 아래가 "그 일에 이르게 된 경로"다. 맨 위의 `Unsafe.park`는 이 스레드가 지금 재워져 있다는 사실이고, 누가 왜 재웠는지는 아래로 내려가며 나온다. `HikariPool.getConnection`에서 `ConcurrentBag.borrow`를 부르다 멈췄으니, HikariCP가 풀에서 빌려줄 커넥션이 생길 때까지 스레드를 재워 둔 것이다. "커넥션을 기다리는 중"이라는 해석은 이렇게 스택의 프레임에서 나온다. 더 아래의 `OrderService.getOrders`까지 내려가면 어느 서비스 코드가 커넥션을 원했는지도 나온다.

헤더의 `cpu=`와 `elapsed=` 두 필드도 같이 봐 두면 좋다. `cpu=`는 그 스레드가 생성된 뒤 지금까지 사용한 CPU 시간의 누적치고, `elapsed=`는 생성된 뒤 흐른 벽시계 시간이다. 둘의 비율이 곧 그 스레드의 바쁨이다. `elapsed=3600s`에 `cpu=120ms`면 한 시간 내내 거의 잠만 잔 스레드고, `elapsed=31s`에 `cpu=29s`면 살아 있는 내내 CPU를 태운 스레드다. 덤프 여러 장을 비교할 때 특히 유용한데, 장과 장 사이에 `cpu=`가 늘었는지가 "일하는 중"과 "멈춤"을 가른다.

상태는 여섯 가지 중 하나다.

| 상태 | 의미 | 비고 |
|------|------|------|
| RUNNABLE | 실행 중이거나 실행 가능 | 소켓 I/O 대기도 여기 포함된다 (아래 패턴 2 참고) |
| BLOCKED | `synchronized` 모니터 락 획득 대기 | 락 경합의 직접 신호 |
| WAITING | 무기한 대기 (`park`, `wait`, `join`) | 유휴 풀 스레드의 정상 상태이기도 하다 |
| TIMED_WAITING | 시간제한이 있는 대기 (`sleep`, 타임아웃 `park`) | 풀 대기, 주기 작업 |
| NEW / TERMINATED | 시작 전 / 종료 후 | 덤프에서 거의 안 보인다 |

덤프 하나에 스레드가 수백 개다. 처음부터 한 줄씩 읽는 것이 아니라, 분포부터 세고 무리를 찾는다.

```bash
grep 'java.lang.Thread.State' td_1.txt | sort | uniq -c | sort -rn
```

이 분포를 판단하려면 정상 상태의 덤프가 원래 어떤 모습인지 알아야 한다. 덤프의 대부분은 원래 대기 상태다. 유휴 톰캣 워커는 작업 큐 `poll`에서 TIMED_WAITING이 정상이고, 스케줄러·풀 관리 스레드도 대부분 대기 상태로 산다. WAITING이 많다는 것 자체는 아무 문제가 아니다. 문제는 두 가지 질문으로 좁힌다. **기다리면 안 되는 스레드가 무엇을 기다리고 있는가**(스택), 그리고 **여러 장에 걸쳐 같은 자리에 있는가**(반복).

"같은 자리" 판정에서 주의할 것이 앞에서 예고한 그 경우다. 큐를 소비하는 배치 워커처럼 루프를 도는 스레드는 100번째 아이템을 처리하는 중이어도 석 장 내내 같은 스택으로 찍힌다. 멈춘 것인지 일하는 중인지는 상태와 `cpu=`로 가른다. RUNNABLE이면서 장 사이에 `cpu=`가 늘고 있으면 같은 코드를 돌며 일하는 중이고, WAITING이나 BLOCKED인 채 같은 락 주소를 기다리며 `cpu=`도 그대로면 멈춘 것이다. 이렇게 좁힌 다음 대표적인 패턴에 대조한다.

**패턴 1 — 풀 고갈: 전원이 같은 곳에서 기다린다.** 톰캣 워커 수백 개가 전부 위 예시처럼 `HikariPool.getConnection`에서 TIMED_WAITING이면 커넥션 풀 고갈이다. 이때 진짜 질문은 "그럼 커넥션을 쥔 채 안 놓는 스레드는 누구인가"다. 같은 덤프 안에서 스택에 트랜잭션·쿼리 실행이 들어 있는 소수의 스레드를 찾으면, 그들이 무엇을 하느라 커넥션을 점유 중인지(느린 쿼리, 외부 호출, 락 대기)가 보인다. 계산으로만 이해했던 장애가 덤프 한 장으로 확정되는 순간이다.

**패턴 2 — RUNNABLE의 함정: 밖에서 멈췄다.** 소켓 read에 블로킹된 스레드는 OS 관점에서는 대기 중이지만 JVM은 RUNNABLE로 보고한다. 외부 API가 응답을 안 줘서 멈춘 스레드는 WAITING이 아니라 `SocketInputStream.read`나 `SSLSocketImpl` 위의 RUNNABLE로 보인다. "전부 RUNNABLE인데 왜 안 움직이지" 싶은 덤프에서 스택 상단이 read 계열이면 서버 안이 아니라 밖을 — 그리고 타임아웃 설정이 없는 HTTP 클라이언트를 — 의심해야 한다.

**패턴 3 — 데드락: JVM이 대신 찾아 준다.** `synchronized`나 `ReentrantLock`이 서로 물린 데드락은 직접 찾을 필요가 없다. 덤프 끝부분에 감지 결과가 붙는다.

```
Found one Java-level deadlock:
=============================
"pool-2-thread-1":
  waiting to lock monitor 0x0000ffff902d1e00 (object 0x00000006c1a2b3c8, a java.lang.Object),
  which is held by "pool-2-thread-2"
"pool-2-thread-2":
  waiting to lock monitor 0x0000ffff902d4f00 (object 0x00000006c1a2b3d8, a java.lang.Object),
  which is held by "pool-2-thread-1"
```

누가 어떤 락을 쥔 채 어떤 락을 기다리는지 순환 고리를 그대로 보여주므로, 남은 일은 두 코드 경로의 락 획득 순서를 맞추는 것뿐이다.

**패턴 4 — CPU 100%: OS와 대조한다.** CPU를 태우는 스레드는 덤프만으로도 `cpu=` 값으로 추릴 수 있지만, 고전적인 방법은 OS와의 대조다. `top -H`로 CPU를 먹는 OS 스레드의 TID를 찾고, 16진수로 바꿔 덤프의 `nid`와 매칭한다.

```bash
top -H -p 1              # CPU 상위 스레드의 TID 확인
printf '%x\n' 12345      # TID → 16진수 (예: 3039)
grep 'nid=0x3039' td_1.txt
```

매칭된 스레드가 석 장 내내 RUNNABLE로 같은 코드 위에 있으면, 그 스택이 무한 루프이거나 폭주 지점이다.

### 스레드 덤프에도 분석 도구가 있나

힙 덤프의 MAT 같은 결정판은 스레드 덤프 쪽에는 없다. 덤프 자체가 사람이 읽을 수 있는 텍스트라 grep과 눈으로 충분한 경우가 많아서다. 그래도 수백 개 스레드를 훑는 일이 부담스러우면 선택지가 있다.

- **[fastthread.io](https://fastthread.io/)** — 덤프 파일을 업로드하면 상태 분포, 동일 스택 그룹핑, 데드락 여부를 시각화해 준다. 가장 널리 쓰이지만 "업로드"라는 점이 걸린다. 덤프에는 내부 패키지명과 클래스 구조가 그대로 담기므로, 외부 전송이 회사 정책에 걸리는지 먼저 확인해야 한다.
- **[Spotify Thread Dump Analyzer](https://spotify.github.io/threaddump-analyzer/)** — 같은 분석을 브라우저 안에서만 처리한다. 서버로 전송하지 않고, 오픈소스라 내려받아 로컬에서 열 수도 있다. 외부 업로드가 걸릴 때의 대안이다.
- **IntelliJ IDEA** — 덤프 텍스트를 복사해 Analyze > Stack Trace or Thread Dump에 붙여 넣으면 스택이 코드로 점프할 수 있는 링크로 정리된다. 덤프를 읽으며 실제 코드를 오갈 때 편하다.

어느 도구를 쓰든 해 주는 일은 같다. 상태를 세고, 같은 스택끼리 묶고, 데드락을 표시하는 것 — 앞에서 손으로 했던 그 순서다.

## 덤프는 장애가 난 뒤에 준비할 수 없다

두 덤프를 관통하는 결론은 분석 기법이 아니라 준비다. 힙 덤프의 골든타임은 OOM이 터지는 바로 그 순간이고, 그 순간에 사람은 없다. 스레드 덤프는 사람이 뜰 수 있지만, 컨테이너에 들어가는 길과 도구가 미리 준비돼 있어야 뜰 수 있다. 그래서 체크리스트로 마무리한다.

**힙 덤프 — JVM이 알아서 뜨게**

- `-XX:+HeapDumpOnOutOfMemoryError` + `-XX:HeapDumpPath` — 켜지 않을 이유가 없다
- `-XX:+ExitOnOutOfMemoryError` — 반쯤 죽은 프로세스로 트래픽을 받지 않는다
- `-XX:OnOutOfMemoryError` 훅 — 컨테이너 밖으로 반출하고 알림을 보낸다
- 덤프 크기(≈ 최대 힙)만큼의 디스크 여유가 있는지
- 업로드 도구가 이미지에, 쓰기 권한이 task role에 있는지
- 덤프 저장소의 접근 통제와 수명주기 — 힙에는 개인정보와 시크릿이 들어 있다

**스레드 덤프 — 사람이 바로 뜰 수 있게**

- 컨테이너 진입 경로 — ECS Exec 활성화와 IAM 권한
- 이미지에 `jcmd`가 있는지(JDK 이미지) — 없다면 `kill -3` 경로 숙지
- `kill -3` 출력이 로그 파이프라인 어디로 흘러가는지 미리 확인
- "5초 간격 3장" 같은 수집 절차를 런북에 적어 두기

메트릭 그래프는 무슨 일이 있었는지 알려주지만, 왜였는지는 덤프만 알려준다. 그리고 덤프는 준비된 시스템에만 남는다.

## 참고 자료

- [Eclipse Memory Analyzer (MAT)](https://eclipse.dev/mat/)
- [Java SE 21 Troubleshooting Guide](https://docs.oracle.com/en/java/javase/21/troubleshoot/)
- [`java.lang.Thread.State` Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.State.html)
- [Amazon ECS Exec 문서](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-exec.html)
