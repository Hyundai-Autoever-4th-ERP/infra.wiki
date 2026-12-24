# 로드밸런서가 꺼지면 같은 주소를 어떻게 계속 쓸까?

[로그인 요청을 따라가 보니](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/sso-login-flow) 웹 서버 두 대 앞에 로드밸런서(LB)가 한 대 있었다. 이 장비의 전원을 뽑으면 뒤에 있는 서버가 다 살아 있어도 로그인 화면을 열 수 없다. **한 곳이 멈췄을 때 서비스 전체가 멈추는 지점**을 단일 장애점(SPOF)이라고 한다.

이번에는 같은 네트워크에 리눅스 장비 두 대를 두고 한 대가 요청을 받는다고 가정한다. 운영 중인 장비를 **Active**, 대신 일할 준비를 하는 장비를 **Standby**라고 부른다.

## 직원은 주소를 하나만 아는데 LB는 두 대다. IP는 어디에 적을까?

이 예시에서는 두 장비 모두 Nginx로 요청을 분산하고 Keepalived로 접속 주소를 관리한다. 각 장비의 `/etc/keepalived/keepalived.conf`에 같은 서비스 주소를 적어 둔다. 이 주소를 **가상 IP(VIP)**라고 한다. 평소에는 LB 1의 네트워크 인터페이스에만 이 주소가 하나 더 붙는다.

| 시점 | LB 1의 주소 | LB 2의 주소 | 직원이 접속하는 주소 |
| --- | --- | --- | --- |
| 평소 | `.11`과 **`.100`** | `.12` | `192.168.0.100` |
| LB 1 전원 꺼짐 | 응답 없음 | `.12` | `192.168.0.100` |
| 전환 후 | 응답 없음 | `.12`와 **`.100`** | `192.168.0.100` |

세 주소의 앞자리는 모두 `192.168.0`이다. LB 2는 이미 `.100`을 알고 있어서 꺼진 장비로부터 주소를 전달받을 필요가 없다.

## LB 2는 언제부터 대신 받을까?

```mermaid
sequenceDiagram
    participant A as LB 1
    participant B as LB 2
    participant N as 같은 네트워크의 장비
    A->>B: 운영 중이라는 신호
    A->>B: 1초 뒤 다시 신호
    Note over A: 전원 꺼짐
    Note over B: 마지막 신호 이후 약 3.6초 경과
    B->>B: 네트워크 인터페이스에 VIP 추가
    B->>N: 이제 이쪽으로 전달
```

1. LB 1은 주기적으로 자기가 운영 중임을 알린다. 이 신호를 보내고 어느 장비가 VIP를 맡을지 정하는 약속이 **VRRP**다.
2. LB 2는 신호를 받을 때마다 대기 시간을 다시 센다. 시간이 다 지나면 스스로 VIP를 붙인다. 장애가 났을 때 대기 장비가 일을 이어받는 과정을 **장애 전환(Failover)**이라고 한다.
3. LB 2는 같은 네트워크의 장비에 ‘이제 .100으로 보낼 데이터는 내 네트워크 장치로 보내면 된다’고 알린다. IPv4에서 이렇게 먼저 알리는 메시지를 **GARP**라고 한다. 직원은 원래 주소로 새 연결을 맺을 수 있다.

<details>
<summary>왜 3초가 아니라 약 3.6초일까?</summary>

이 예시의 설정값이다. `eth0`은 서버의 네트워크 연결 장치 이름이다.

| 설정 | LB 1 | LB 2 |
| --- | --- | --- |
| VIP를 붙일 장치 `interface` | `eth0` | `eth0` |
| 같은 그룹을 식별하는 `virtual_router_id` | 51 | 51 |
| 우선순위 `priority` | 150 | 100 |
| 신호 간격 `advert_int` | 1초 | 1초 |

VRRP의 기본 계산은 신호 간격 세 번에 우선순위에 따른 짧은 대기 시간을 더한다. LB 2의 우선순위가 100이면 `3 + (256 − 100) / 256`으로 약 3.61초다. 마지막 신호를 받은 뒤 LB 2가 판단하기까지의 시간이다. 실제로 화면이 다시 열리기까지는 네트워크가 새 경로를 반영하고 브라우저가 재시도하는 시간도 걸린다.

[VRRP 대기 시간 계산](https://www.rfc-editor.org/rfc/rfc9568.html#section-6.1) · [대기 장비가 운영을 시작하는 순서](https://www.rfc-editor.org/rfc/rfc9568.html#section-6.4.2)

</details>

**장비는 살아 있고 Nginx만 멈추면?** Keepalived가 계속 신호를 보낼 수 있다. Nginx가 실제로 요청을 처리하는지 따로 확인하고, 실패하면 VIP를 내려놓거나 우선순위를 낮추도록 설정한다. [Keepalived의 서비스 검사 예시](https://docs.f5.com/nginx/admin-guide/high-availability/ha-keepalived/)

## 우선순위가 높은 LB 1이 복구되면 또 바뀔까?

기본 동작에서는 복구된 LB 1이 우선순위를 비교해 VIP를 다시 가져간다. 우선순위가 높은 장비가 운영을 맡는 동작을 **선점**, 원래 장비로 돌아가는 것을 **복귀(Failback)**라고 부른다.

LB 1이 켜졌다 꺼지기를 반복하면 직원의 연결이 전환 때마다 끊길 수 있다. 이때는 `nopreempt`로 LB 2가 계속 맡게 하거나, `preempt_delay`로 복귀를 늦출 수 있다. 두 옵션 모두 적용할 장비의 초기 상태를 `BACKUP`으로 두어야 한다. [Keepalived 설정 설명](https://github.com/acassen/keepalived/blob/b38ee9add96b15bab6287275e238af39e927f4db/doc/man/man5/keepalived.conf.5.in#L2198-L2223)

## 그런데 LB 1이 멀쩡하고 두 장비 사이의 신호만 끊긴다면?

LB 2가 기다리는 동안 어떤 일이 벌어졌는지 비교해 보자.

| 실제 상황 | LB 2가 관찰한 것 | LB 2가 VIP를 붙인 뒤 |
| --- | --- | --- |
| LB 1의 전원이 꺼졌다 | 신호가 오지 않는다 | LB 2만 VIP를 사용한다. |
| 두 장비 사이의 VRRP 통신만 끊겼다 | 신호가 오지 않는다 | LB 1과 LB 2가 모두 VIP를 사용한다. |

**두 경우가 LB 2에게는 똑같이 보인다.** 한 대만 운영해야 하는데 양쪽이 각자 운영을 계속하는 상황을 **스플릿 브레인(Split Brain)**이라고 한다. 신호가 끊기면 우선순위를 비교할 정보도 없다. `nopreempt`나 각자의 Nginx 검사만으로는 이 상황을 막을 수 없다.

**통신이 돌아오면?** 양쪽이 모두 운영 중일 때 우선순위가 높은 LB 1의 신호를 받은 LB 2는 대기로 돌아간다. [두 운영 장비가 다시 만났을 때의 규칙](https://www.rfc-editor.org/rfc/rfc9568.html#section-6.4.3)

## 두 장비가 다 살아 있으면 누가 결정할까?

여기부터는 **Corosync와 Pacemaker로 VIP를 관리하는 별도 구성**이다. 앞의 Keepalived 예시에는 투표 기능이 없다. Corosync가 서로 통신할 수 있는 장비를 파악하고, Pacemaker가 그 결과와 운영 규칙에 따라 VIP 같은 자원을 관리한다.

LB가 두 대면 통신이 끊겼을 때 1대 대 1대로 갈린다. 그래서 두 장비와 별도로 통신할 수 있는 **중재자(Witness)**에게 한 표를 맡긴다. 운영에 필요한 최소 표 수를 **정족수(Quorum)**라고 한다. 여기선 전체 3표 중 2표가 필요하다.

```mermaid
flowchart TD
    q["중재자 · 한 표"] -->|이 예시에서 표를 받은 쪽| a["LB 1 · 자기 표와 중재자 표"]
    q -.- b["LB 2 · 자기 표만 보유"]
    a -. "서로 통신 불가" .- b
```

**중재자에게는 양쪽 모두 정상으로 보이지 않을까?** 두 장비 모두 중재자와 통신할 수 있다. 각 LB의 프로그램(QDevice)은 자기가 볼 수 있는 구성원 목록을 보낸다. 두 목록이 각각 ‘LB 1만 보임’, ‘LB 2만 보임’으로 갈리면 별도 장비에서 동작하는 중재 프로그램(QNetd)이 규칙에 따라 한쪽에만 표를 준다.

예를 들어 Corosync의 중재 방식인 `ffsplit`에서는 연결된 구성원 수와 추가 점검 결과 등을 고려한다. 이전에 정족수를 확보했던 그룹까지 고려한 뒤에도 조건이 같다면 기본 동점 규칙은 **노드 ID가 가장 작은 장비가 속한 쪽**이다. 노드 ID는 장비에 붙인 식별 번호다. 앞에서 쓴 VRRP 우선순위 150과 100은 이 투표에 쓰이지 않는다. [Corosync의 동점 처리 규칙](https://github.com/corosync/corosync-qdevice/blob/main/man/corosync-qdevice.8#L202-L237)

**표를 못 받은 장비가 계속 일하면?** 기존 장비가 자원을 놓았는지 확인할 수 없을 때 전원을 끄는 등 외부 수단으로 격리한다. 이를 **펜싱(Fencing)**이라고 한다. 운영할 쪽을 결정해도 기존 장비를 확실히 멈출 방법이 필요하다. [정족수와 격리를 함께 쓰는 이유](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html-single/configuring_and_managing_high_availability_clusters/index)

### 중재자도 꺼지면?

| 서로 통신할 수 있는 장비 | 확보한 표 | 위 구성의 동작 |
| --- | --- | --- |
| LB 1과 LB 2만 남음 | 2표 | 두 장비끼리 과반수를 확보해 계속 운영한다. |
| LB 2와 중재자만 남음 | 2표 | 기존 장비의 격리를 확인하고 LB 2가 운영할 수 있다. |
| LB 2만 남음 | 1표 | 기본 정책에서는 과반수가 없어 관리 중인 VIP를 내린다. |

중재자는 직원의 로그인 요청을 통과시키는 장비가 아니다. 중재자 한 대가 꺼져도 두 LB가 서로 통신하면 로그인 경로는 남는다. 중재자를 LB와 다른 전원과 네트워크에 두는 이유도 한 번의 장애로 두 표를 잃지 않기 위해서다. [중재 장치 배치와 제약](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_high_availability_clusters/assembly_configuring-quorum-devices-configuring-and-managing-high-availability-clusters)

**그럼 중재자를 하나 더 두면?** 이 구성에서는 클러스터 하나에 중재 장치를 하나만 설정할 수 있다. 표 계산만 해 봐도 세 표 중 두 표가 필요한 경우와 네 표 중 세 표가 필요한 경우 모두 한 표까지만 잃을 수 있다. 과반수 방식으로 두 표를 잃고도 운영하려면 독립적인 다섯 표 중 세 표가 남아야 한다.

### 그냥 LB 세 대가 투표하면 안 될까?

된다. 세 대에 한 표씩 주면 한 대가 꺼져도 두 표가 남는다. LB 한 대를 잃었을 때도 트래픽을 처리할 수 있는 후보가 두 대 남는 장점이 있다. 두 대로 충분하다면 세 번째 장비에는 중재만 맡겨도 된다. 중재자는 로그인 트래픽을 처리할 용량까지 갖출 필요가 없고, 여러 클러스터의 중재를 겸할 수 있다.

여기까지 정한 것은 **누가 운영을 계속해도 되는가**다. 세 대가 모두 요청을 받게 하려면 이번에는 직원의 연결을 어느 장비로 보낼지 정해야 한다.

---

[이전 글 · 로그인과 인증 서버](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/sso-login-flow) · [위키 홈](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki) · **다음 글** · [LB 세 대 앞에 또 LB가 필요할까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/active-active-routing)
