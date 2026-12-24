# 알림 연결이 끊기면 로그인도 풀릴까?

지점 직원이 발주 승인을 기다리며 알림함을 열어 뒀다. 그 사이 [라우터가 LB 1로 가는 길을 지웠다](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/active-active-routing). 옆자리 직원은 같은 주소로 잘 접속하는데 내 알림만 한동안 조용하다.

알림함을 새로 열었더니 비밀번호를 묻지 않고 승인 알림도 보였다. **그렇다면 무엇이 끊겼고, 무엇이 남아 있었을까?**

## 끊긴 연결과 남아 있는 기록

| 확인할 것 | 직원에게 보이는 현상 | 다시 이어 가려면 |
| --- | --- | --- |
| 브라우저와 서버 사이의 연결 | 실시간 변경 신호가 오지 않는다. | 연결을 다시 맺는다. |
| 로그인 상태 | 이미 받은 토큰이 여전히 유효하면 목록을 조회할 수 있다. | 새 요청에서도 인증 검사와 권한 확인을 거친다. |
| 업무 기록 | 연결이 끊긴 동안에도 서버가 알림을 저장했을 수 있다. | DB에 저장된 최신 목록을 다시 읽는다. |

현대파츠는 서버가 화면에 변경 사실을 알려 주는 **SSE**를 쓴다. 연결을 길게 열어 두고 알림함이 달라졌을 때 `changed` 신호를 보낸다. 직원이 읽을 내용은 목록 조회로 가져온다.

```mermaid
sequenceDiagram
    participant U as 지점 화면
    participant S as 알림 서비스
    participant D as 알림 DB
    Note over U,S: 실시간 연결 끊김
    S->>D: 승인 알림 저장
    Note over U: 변경 신호를 받지 못함
    U->>S: 유효한 토큰으로 다시 연결
    S-->>U: ready
    U->>S: 최신 목록 요청
    S->>D: 이 직원의 알림 조회
    S-->>U: 승인 알림이 포함된 목록
```

[현대파츠 알림의 재접속 절차](https://github.com/Hyundai-Autoever-4th-ERP/erp-notification/#실시간-연결과-재접속)에서 첫 연결과 재접속 모두 `ready`를 받으면 목록을 다시 읽도록 한 이유다. **끊긴 동안의 신호는 재생되지 않는다.** 알림 자체가 저장되지 않았다면 목록을 다시 읽어도 나오지 않는다. 그때는 [보낸 쪽의 발송 기록](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/notification-retry)을 확인한다.

## 로그인 기록처럼 TCP 연결도 Redis에 넣으면 될까?

[첫 글](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/sso-login-flow)에서 세션을 공유한 서버는 직원의 쿠키를 보고 Redis에서 로그인 기록을 찾았다. 새 연결을 맺은 뒤에도 같은 사람임을 확인할 수 있었다.

이번에는 기존 연결을 한 번도 끊지 않고 이어받고 싶다. 데이터를 보낸 순서대로 빠짐없이 전달하는 통신 방식인 **TCP**에서는 두 끝이 어디까지 주고받았는지 기억한다. 이때 데이터에 붙이는 순서 번호는 바이트 단위다. 한글 한 글자도 여러 바이트가 될 수 있다.

예를 들어 LB 1이 102번 바이트를 받고 아직 뒤쪽 서버에 넘기지 못했다. Redis에 ‘다음은 103번’만 저장해 뒀다면 LB 2는 **102번의 내용**을 어디서 가져올까?

일반적인 리눅스에서는 운영체제가 통신의 한쪽 끝인 **소켓**을 관리한다. 아직 읽지 않은 데이터, 다시 보낼 데이터, 다음에 받을 번호가 함께 필요하다. 이 정보를 복사하더라도 새 장비에 통신 상태를 복원하고 네트워크를 오가는 데이터 조각인 **패킷**도 그 장비로 보내야 한다. HTTPS 암호화를 LB에서 풀었다면 암호화 상태도 이어받아야 한다. [TCP가 기억하는 상태](https://www.rfc-editor.org/rfc/rfc9293.html#section-3.3) · [리눅스 소켓 복원 예](https://github.com/checkpoint-restore/criu/blob/criu-dev/soccr/soccr.h#L158-L214)

## LB끼리 연결 정보를 복제하면?

먼저 **누가 브라우저에 수신 확인을 보내는지**에 따라 경우가 갈린다. TCP가 보내는 수신 확인을 **ACK**라고 부른다.

| 예시 | TCP 연결은 어디까지 이어지나? | 대기 장비가 알아야 하는 것 |
| --- | --- | --- |
| 패킷을 전달하는 리눅스 IPVS | 브라우저에서 실제 서버까지 이어진다. | 이 연결의 패킷을 어느 서버로 보냈는지와 주소 변환 정보 등 |
| 양쪽 연결을 직접 맺는 프록시 | LB가 브라우저의 연결을 받고 실제 서버에 따로 연결한다. | 양쪽 연결의 진행 상태와 전달 중인 데이터 등 |

**IPVS Sync**는 연결을 어느 서버로 보낼지 결정한 기록을 복제한다. 102번 바이트를 백엔드로 전달하기 전에 LB가 꺼졌다면 백엔드는 아직 그 바이트를 받았다고 확인하지 않았다. 전환 후 재전송한 패킷을 같은 백엔드로 보내면 이어 갈 수 있다. 연결 기록이 복제되기 전에 꺼지면 이 경로를 잃을 수 있다. [IPVS가 복제하는 항목](https://www.linuxvirtualserver.org/docs/sync.html) · [커널의 동기화 주기](https://www.kernel.org/doc/html/latest/networking/ipvs-sysctl.html)

**연결 미러링(Connection Mirroring)**을 지원하는 장비는 대기 장비에 연결 상태를 복제해 기존 통신을 이어받을 수 있다. 지원하는 통신 방식과 복제 범위는 장비 설정에 따라 다르다. LB 2에만 상태를 복제했는데 ECMP가 LB 3으로 보내면 LB 3에는 이어받을 기록이 없다. [F5의 연결 미러링 예시](https://techdocs.f5.com/kb/en-us/products/big-ip_ltm/manuals/product/bigip-device-service-clustering-admin-12-0-0/7.html)

## 102번을 받자마자 꺼진다면?

이번에는 브라우저와 직접 TCP 연결을 맺은 LB가 101번까지 받았다. 브라우저가 이어서 **102번 한 바이트만** 보낸다. `ACK 103`은 ‘102번까지 다 받았고 다음은 103번’이라는 뜻이다. 아래는 장애 시점을 바꿔 본 예시다.

### 먼저 ACK를 보냈는데 복제 전에 꺼졌다면?

브라우저가 `ACK 103`을 받았다. 그런데 102번이 아직 실제 서버에도, LB 2에도 전달되지 않았다면 남은 장비에는 그 내용이 없다. 브라우저의 TCP는 이미 확인받은 바이트를 자동으로 다시 보내지 않는다.

### 먼저 복제했는데 ACK를 보내기 전에 꺼졌다면?

이번에는 102번의 내용과 ‘다음은 103번’이라는 상태까지 LB 2에 복제했고, LB 2가 같은 TCP 연결을 복원했다고 가정한다.

```mermaid
sequenceDiagram
    participant C as 브라우저
    participant A as LB 1
    participant B as LB 2
    C->>A: 102번 한 바이트
    A->>B: 내용과 다음 수신 번호 103 복제
    Note over A: ACK 전송 전 장애
    Note over B: 기존 연결 인계
    C->>B: 확인을 못 받아 102번 재전송
    B->>B: 이미 받은 범위이므로 중복 제거
    B-->>C: ACK 103
```

같은 연결에서 102번을 두 번 받더라도 TCP는 중복된 부분을 애플리케이션에 두 번 건네지 않는다. [TCP의 중복 처리 규칙](https://www.rfc-editor.org/rfc/rfc9293.html#section-3.10.7.4)

복제가 끝날 때까지 기다린 뒤 응답하는 **동기 복제**는 그만큼 응답 시간이 늘 수 있다. **비동기 복제**는 먼저 응답하고 복제를 뒤따라가게 할 수 있지만 장애 직전 기록을 잃을 여지가 있다.

장애 복구 목표도 두 가지로 나눠 물어볼 수 있다. ‘알림함을 몇 분 안에 다시 열 수 있어야 하나?’는 **복구 시간 목표(RTO)**다. ‘장애 직전 몇 분 동안 저장한 기록까지 잃어도 되는가?’는 **복구 시점 목표(RPO)**다. 화면이 빨리 돌아온 것만 보고 직전 알림이 모두 남았다고 판단할 수는 없다. [복구 시간과 복구 시점 목표](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/disaster-recovery-dr-objectives.html)

## 그러면 같은 주문이 두 번 생기는 건 언제일까?

직원이 주문을 보냈고 구매 서버는 DB에 저장했다. 성공 응답이 화면에 도착하기 전에 연결이 끊겨 직원이 다시 ‘저장’을 누른다. 이때 서버에는 **HTTP 요청이 새로 한 건** 도착한다. TCP의 바이트 번호만 보고 앞서 완료한 주문인지 알아낼 수 있을까?

---

[이전 글 · 여러 LB로 가는 경로](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/active-active-routing) · [위키 홈](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki) · **다음 글** · [저장을 두 번 눌러도 주문을 한 건만 남기려면?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/idempotency-and-locks)
