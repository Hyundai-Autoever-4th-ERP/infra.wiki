# 저장을 두 번 눌러도 주문을 한 건만 남기려면?

직원이 브레이크 디스크 7개를 주문했다고 하자. 화면에 로딩 표시만 남아 다시 저장했다. 잠시 뒤 같은 직원이 같은 부품 7개를 정말로 한 번 더 주문했다.

서버에는 수량도, 부품도, 사번도 똑같은 요청이 세 번 들어왔다. **어떤 두 건을 같은 주문으로 봐야 할까?**

## 주문을 시작할 때 번호를 한 번 정한다

한 가지 방법은 화면에서 주문 작성을 시작할 때 이 작업을 구별할 값을 정하고, 재시도할 때 같은 값을 보내는 것이다. 이 값을 **멱등성 키**(Idempotency Key)라고 한다. 아래는 주문 내용과 함께 부가 정보를 보내는 칸인 HTTP 요청 헤더에 이 키를 넣는 설계 예시다.

| 화면에서 한 일 | `Idempotency-Key` | 서버에서 확인할 결과 |
| --- | --- | --- |
| 7개 주문 저장 | `order-A` | 주문 한 건 생성 |
| 응답이 없어 같은 주문을 다시 저장 | `order-A` | 처음 만든 주문을 찾아 반환 |
| 같은 키로 수량만 8개로 바꿔 제출 | `order-A` | 내용이 달라 충돌로 처리 |
| 새 주문서에 다시 7개 입력 | `order-B` | 두 번째 주문 생성 |

같은 작업을 여러 번 요청해도 업무 결과가 한 번 처리했을 때와 같으면 **멱등성**이 있다고 한다. 재시도할 때마다 새로운 키를 만들면 서버는 두 번째 줄과 네 번째 줄을 구분할 수 없다. [HTTP 재시도와 멱등성](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2) · [같은 키의 요청 내용을 비교하는 예](https://docs.stripe.com/api/idempotent_requests)

## 두 서버가 동시에 조회하면 둘 다 없다고 나오지 않을까?

가능하다. 서버 두 대가 같은 DB를 사용하더라도 조회와 저장 사이에 다른 요청이 들어올 수 있다.

| 순서 | 서버 A | 서버 B |
| --- | --- | --- |
| 1 | `order-A` 조회 → 없음 | |
| 2 | | `order-A` 조회 → 없음 |
| 3 | 주문 저장 | 주문 저장 |

이처럼 처리 순서에 따라 결과가 달라지는 상황을 **경쟁 상태**(Race Condition)라고 한다. 관련된 작업을 한 묶음으로 처리하는 **트랜잭션**을 각 요청에 적용해도 기본 설정에서 두 조회가 모두 ‘없음’을 볼 수 있다. 한 서버의 자바 코드에 `synchronized`를 붙여도 다른 서버는 그 잠금을 공유하지 않는다.

그래서 같은 키가 두 번 들어오면 **DB가 두 번째 저장을 막도록** 한다. PostgreSQL의 `UNIQUE` 제약조건은 지정한 값의 조합을 한 번만 저장하도록 정하는 규칙이다.

위 예시라면 사번과 멱등성 키가 같은 주문이 두 건 저장되지 않도록 한다. 서버 A가 `order-A`로 주문을 저장하고 확정하면 서버 B는 그 주문을 찾아 돌려준다. 이때 키는 같아도 내용이 달라졌다면 충돌로 처리한다.

## 현대파츠 알림에서는 무엇을 같은 요청으로 볼까?

주문 승인 한 건을 직원 A와 B에게 알린다. 승인 사실에 붙인 번호인 `eventId`는 두 직원에게 같다. 이 번호 하나만 중복 검사에 쓰면 A의 알림을 저장한 뒤 B의 알림을 버리게 된다.

그래서 알림 서비스는 이벤트 번호와 수신자 사번을 한 쌍으로 묶었다. 실제 [알림 테이블](https://github.com/Hyundai-Autoever-4th-ERP/erp-notification/blob/b5cee6251aa0199e9f9621fe17fee83ab8cf3f3a/src/main/resources/schema.sql#L1-L14)의 제약조건이다.

```sql
UNIQUE (event_id, recipient_employee_number)
```

발신 서비스는 보낼 이벤트를 DB의 [발송 대기 목록(Outbox)](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/outbox/README.md)에 기록한다. 전송기가 보낸 알림을 수신 측에서 이미 저장했어도 응답이 사라지면 같은 이벤트가 다시 도착할 수 있다. 이때 수신 측에서 [알림을 저장하는 SQL](https://github.com/Hyundai-Autoever-4th-ERP/erp-notification/blob/b5cee6251aa0199e9f9621fe17fee83ab8cf3f3a/src/main/java/erp/notification/repository/NotificationRepository.java#L33-L55) 끝에 다음 두 줄이 있다.

```sql
ON CONFLICT (event_id, recipient_employee_number) DO NOTHING
RETURNING id
```

새로 저장한 경우에만 생성된 ID가 돌아온다. 중복이면 추가 저장을 건너뛰고 기존 알림과 종류, 원본 종류, 원본 ID, 발생 시각을 비교한다. [접수 처리 코드](https://github.com/Hyundai-Autoever-4th-ERP/erp-notification/blob/b5cee6251aa0199e9f9621fe17fee83ab8cf3f3a/src/main/java/erp/notification/service/NotificationService.java#L37-L57)

| 같은 승인 이벤트를 보낸 순서 | 응답 | 직원 A의 알림함 | 직원 B의 알림함 |
| --- | --- | --- | --- |
| A에게 첫 전송 | `202` 접수 | 1건 | 0건 |
| A에게 그대로 재전송 | `202` 접수 | 1건 | 0건 |
| A에게 같은 키로 원본 주문번호를 바꿔 전송 | `409 EVENT_CONFLICT` | 1건 | 0건 |
| B에게 원래 내용 전송 | `202` 접수 | 1건 | 1건 |

[알림 재전송과 중복 판정](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/notification-retry)에서 처음 두 요청을 같은 결과로 처리하는 이유다. `202`가 두 번 왔더라도 새로 저장된 알림은 한 건이다.

### 첫 번째 서버가 아직 저장을 확정하지 않았다면?

서버 A가 먼저 알림을 넣고 서버 B가 같은 키로 저장을 시도했다. 첫 작업이 끝날 때까지 PostgreSQL은 그 키를 넣으려는 두 번째 작업을 기다리게 한다.

```mermaid
flowchart TD
    a["서버 A가 알림 한 건을 넣음"] --> b["같은 키로 저장하려는 서버 B가 대기"]
    b --> result{"서버 A의 작업 결과"}
    result -->|확정 · 커밋| done["B는 추가 저장을 건너뜀"]
    done --> check["기존 알림과 내용 비교"]
    result -->|취소 · 롤백| cancel["B가 직접 저장할 수 있음"]
```

이 그림은 PostgreSQL의 기본 격리 수준인 `Read Committed`와 위 SQL로 설명한 동작이다. 각 조회를 시작할 때 이미 확정된 데이터를 읽기 때문에 B는 중복 저장을 건너뛴 뒤 **다음 조회**에서 A가 확정한 내용을 확인할 수 있다. [중복 키 검사와 대기](https://www.postgresql.org/docs/current/index-unique-checks.html) · [조회 시점과 충돌 처리](https://www.postgresql.org/docs/current/transaction-iso.html#XACT-READ-COMMITTED)

## 서로 다른 주문이 남은 재고 10개를 두고 경쟁하면?

현대파츠의 [12월 18일 재고 동시 처리 사전 검증](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/business-load-test-results#재고와-알림-대조)에 두 경우가 모두 있다.

| 동시에 보낸 요청 | 무엇을 지켜야 하나? | 당시 결과 |
| --- | --- | --- |
| 같은 발주를 두 번 입고 | 한 번 들어온 물건은 한 번만 더한다. | 한 번만 반영됐다. |
| 가용 재고 10개에 서로 다른 주문이 7개씩 승인 요청 | 두 주문 모두 정상이지만 14개를 예약할 수 없다. | 한 건만 승인되고 7개만 예약됐다. |

두 번째 경우는 주문 키가 다르므로 주문번호 중복 검사를 모두 통과한다. 이때 지켜야 할 것은 **예약 수량이 가용 재고를 넘지 않는 것**이다.

<details>
<summary>수량을 확인하고 바꾸는 사이에 다른 요청이 들어오지 않을까?</summary>

가용 수량을 한 행에 저장한다고 가정한 설명용 SQL이다. 실제 ERP에서는 승인 시 예약하고 출고 시 본사 재고를 차감한다.

```sql
UPDATE stock
SET available = available - 7
WHERE warehouse_id = 1 AND item_id = 100 AND available >= 7
RETURNING available;
```

창고와 부품 조합에 해당하는 행이 하나 있다고 하자. 먼저 처리한 요청이 10개에서 7개를 빼고 확정하면 나머지는 3개다. 같은 행을 바꾸려던 두 번째 요청은 기다렸다가 변경된 값에 `available >= 7`을 다시 확인한다. 조건에 맞지 않으니 바뀐 행이 없다.

같은 데이터를 바꿀 때 다른 방법도 있다. 행을 먼저 잠가 다른 변경을 기다리게 하는 방식이 **비관적 잠금**, 처음 읽은 버전과 저장 시점의 버전이 다르면 변경을 거절하는 방식이 **낙관적 잠금**이다. [PostgreSQL의 행 잠금](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-ROWS)

</details>

## DB에서 막을 수 있는데 왜 Redis 분산 락을 쓸까?

월말에 서버 세 대가 같은 창고의 매출 보고서를 동시에 만든다고 가정하자. 맨 마지막에 파일 정보를 저장할 때 `UNIQUE`로 중복을 걸러도 세 대가 이미 주문을 읽고 합계를 계산하고 PDF까지 만들었다.

**분산 락**은 여러 서버가 같은 작업에 들어가기 전에 한 곳에서 작업 권한을 얻도록 하는 방법이다. 예를 들어 세 서버가 같은 달과 창고를 가리키는 `report:2026-12:WH01`로 Redis에 잠금을 요청한다. 먼저 얻은 서버가 보고서를 만들고, 나머지는 이번 실행을 건너뛰거나 완료된 결과를 기다린다.

- 작업 시작을 DB에 먼저 기록할 수 있다면 그 행에 `UNIQUE`를 걸어 한 서버만 일을 시작하게 할 수도 있다. 중간에 멈춘 작업을 언제 다시 맡길지도 정해야 한다.
- 잠금 유효 시간이 30초인데 보고서 생성에 45초가 걸리면, 첫 서버가 일하는 동안 다른 서버가 잠금을 얻을 수 있다. 정상적으로 잠금을 풀어도 다음 날 같은 요청이 다시 들어올 수 있다. [Redis 잠금의 유효 시간과 소유자 확인](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/)

맨 처음 주문 화면으로 돌아가 보자. **첫 주문이 끝난 뒤 다시 누른 저장 버튼**을 알아보려면 앞선 작업의 기록이 필요하다. 같은 순간에 한 서버만 일하게 해도 이미 끝난 주문을 기억해 주지는 않는다.

그래서 이 예시처럼 한 DB에 주문 한 건만 남기는 게 목적이라면 멱등성 키와 `UNIQUE`로 처리할 수 있다. Redis 분산 락을 검토할 때는 **여러 서버가 동시에 시작하면 낭비가 큰 작업이 있는지**부터 살펴본다.

---

[이전 글 · TCP와 알림 재연결](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/tcp-failover) · [위키 홈](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki) · [실제 주문을 다시 보낸 결과](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/integration-acceptance-test#완료한-업무를-다시-요청한-경우)
