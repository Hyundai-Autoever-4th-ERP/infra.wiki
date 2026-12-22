# Grafana와 Prometheus로 개발 서버 장애 범위 좁히기

[**현대파츠 ERP · 개발 서버 대시보드 열기**](https://cog-monitor.duckdns.org/d/erp-dev) · [Grafana 로그인](https://cog-monitor.duckdns.org/login)

**서버 상태는 정상인데 부품 조회만 503으로 실패한다면 어디부터 볼까?** [로컬에서 Redis를 멈춘 실험](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-health)에서 Gateway 상태 점검은 200이었다. 토큰 없이 부품을 조회하면 401이 돌아왔다. 유효한 토큰으로 조회하자 Gateway가 Redis에서 계정 정지 여부를 확인하지 못해 503 `AUTH_UNAVAILABLE`을 반환했다.

그래서 개발 서버에서는 Gateway의 지표 수집, Redis 조회, 공개 주소를 통한 서비스 응답을 각각 확인한다.

## 처음 1분에 볼 세 가지

개발 서버가 켜져 있을 때 위 링크에서 개인 Grafana 계정으로 로그인한다. AWS 콘솔 접속과 포트 포워딩은 필요 없다. 처음 로그인하면 프로필에서 초기 비밀번호를 바꾼다. [대시보드](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/dashboards/overview.json)는 기본으로 최근 1시간을 표시하고 15초마다 갱신한다. 문제가 발생한 시각이 범위를 벗어나면 오른쪽 위에서 조회 시간을 바꾼다.

| 순서 | 화면에서 볼 패널 | 결과에 따라 할 일 |
| --- | --- | --- |
| 1 | **Gateway 지표 수집** | 실패하거나 데이터가 없으면 현재 요청을 받는 Gateway와 내부 수집 경로부터 확인한다. 이때 Redis 패널에 남은 마지막 값으로 현재 상태를 판단할 수 없다. |
| 2 | **Redis 차단 키 조회** | 1번이 정상인데 여기만 실패하면 Redis 연결과 [Gateway 전용 계정의 조회 권한](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-acl)을 확인한다. 정상으로 돌아오면 로그인한 상태에서 같은 요청을 다시 보낸다. |
| 3 | **공개 도메인 · 서비스 상태** | 한 곳만 실패하면 해당 서비스의 상태 주소와 로그를 확인한다. 여섯 곳이 함께 실패하면 공통으로 거치는 도메인 주소, HTTPS 인증서, Nginx와 점검 도구부터 살핀다. |

세 패널이 모두 정상이어도 개별 API는 실패할 수 있다. 예를 들어 부품 조회가 403 `ACCOUNT_SUSPENDED`를 반환하면 [계정 정지 여부](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-suspended-account)를 확인한다. 503이 나오면 응답 본문의 오류 코드까지 확인한다.

## 증상에 맞는 화면 고르기

| 이런 일이 생겼다면 | Grafana에서 먼저 볼 곳 | 무엇을 확인할까? |
| --- | --- | --- |
| 로그인은 되는데 사용자 목록이 열리지 않는다 | [업무 API 최근 점검](https://cog-monitor.duckdns.org/d/erp-api) | 관리자 로그인과 사용자 목록 중 어느 단계가 실패했는지 본다. |
| Grafana까지 열리지 않는다 | [서버 외부의 감시와 복구 순서](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/dev-operations) | AWS에서 예정된 종료, EC2 상태, 외부 감시 실행 시각을 확인한다. |
| 여러 서비스가 동시에 실패한다 | [개발 서버](https://cog-monitor.duckdns.org/d/erp-dev) | 위의 세 패널로 공통 경로와 개별 서비스를 구분한다. |
| 특정 요청만 늦게 돌아온다 | [API 응답 성능](https://cog-monitor.duckdns.org/d/erp-api) | 같은 경로의 요청량, 상태 코드와 p95·p99를 함께 본다. |
| 한 건의 실패 원인을 좁히고 싶다 | [요청 추적과 서비스 로그](https://cog-monitor.duckdns.org/d/erp-logs) | 응답의 요청 ID로 Gateway 기록을 찾고 같은 시각의 서비스 오류를 확인한다. |
| 배포한 뒤 오류가 늘었다 | [Jenkins 빌드와 배포](https://cog-monitor.duckdns.org/d/erp-cicd) | 빌드 번호와 새 버전으로 전환을 확정한 시각을 비교한다. |
| 서버가 느리거나 배포할 공간이 없다 | [서버 자원](https://cog-monitor.duckdns.org/d/erp-infra) | 개발 서버와 Jenkins 서버의 CPU, 메모리, 루트 디스크를 구분해서 본다. |
| 서버 부하를 일으킨 프로그램을 찾고 싶다 | [컨테이너별 자원](https://cog-monitor.duckdns.org/d/erp-containers) | 같은 시간에 CPU나 메모리 사용이 늘어난 컨테이너를 찾는다. |
| DB 조회가 느리거나 연결이 끊긴다 | [RDS 상태](https://cog-monitor.duckdns.org/d/erp-db) | 연결 수, 가용 메모리, 남은 공간과 읽기·쓰기 지연을 비교한다. |
| 주문 승인 알림이 오지 않는다 | [알림 Outbox와 경보](https://cog-monitor.duckdns.org/d/erp-outbox) | 판매의 발신 기록부터 확인한 뒤 알림 서비스의 전달 내역을 본다. |

## 공개 경로의 응답 시간

[API 응답 성능](https://cog-monitor.duckdns.org/d/erp-api)에서 같은 시각에 여섯 서비스 중 어디가 느려졌는지 비교한다. 개발 EC2에서 15초마다 각 서비스의 공개 상태 확인 주소를 호출한다.

| 구간 | 걸린 시간 |
| --- | --- |
| DNS 조회 | 도메인에 연결된 IP 주소를 찾는 시간 |
| TCP 연결 | 해당 주소의 서버에 연결하는 시간 |
| TLS 협상 | HTTPS 통신을 준비하는 시간 |
| 첫 응답 대기 | 요청을 보낸 뒤 첫 응답이 올 때까지 걸린 시간 |

성공한 검사만 표시하므로 빈 구간은 0ms로 해석하지 않는다. 먼저 개발 서버 개요에서 서비스 상태를 확인한다. AWS Lambda도 1분마다 별도로 접속한다. 같은 대상이 두 번 연속 실패하면 마지막 검사에서 확인한 원인을 메일에 담고, 복구되면 한 번 더 알린다.

2026년 12월 21일 15시 46분 43초(한국 시간)에 노트북에서 부품 상태를 확인하던 중 주소 조회가 한 차례 실패했다. 전후 2분씩 개발 EC2에서 수집한 96건은 모두 성공했고 AWS 외부 감시에서도 같은 시각에 오류가 없었다. 이 기록만으로는 어느 DNS 서버에서 문제가 생겼는지 알 수 없다. [실패한 위치에서 확인할 항목과 배포 재개 방법](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/jenkins-deployment-recovery#dns-조회가-실패하면)

## 예시 1. 배포한 뒤 부품 조회가 느려졌다

1. **배포 시각을 맞춘다.** Jenkins에서 빌드가 성공해도 개발 서버가 이전 버전으로 응답할 수 있다. 그래프의 배포 표시는 새 슬롯으로 전환을 확정한 시점이다. 해당 시각 전후로 같은 경로의 요청량과 오류율을 비교한다.
2. **얼마나 많은 요청이 느렸는지 본다.** 예를 들어 최근 5분의 p95가 300ms라면 약 95%가 300ms 안에 응답을 시작했다는 뜻이다. p99만 크게 늘었다면 일부 요청이 유독 느려졌을 수 있다. 요청이 적을 때는 한두 건이 결과를 크게 바꾼다.
3. **다른 서비스도 느렸는지 본다.** 부품만 느리면 부품 컨테이너와 로그를 확인한다. 여러 서비스가 함께 느려지면 EC2의 가용 메모리, 공유 RDS의 연결 수와 지연을 먼저 확인한다. [디스크와 DB 복구 절차](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/dev-operations)에 경보 기준과 조치 순서가 있다.

[Gateway](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/api-gateway/src/main/java/erp/gateway/observability/RequestTraceFilter.java)는 응답 헤더를 보내기 직전까지 시간을 잰다. p95·p99는 구간별 요청 수로 추정하므로 10초를 넘는 지연은 구분하기 어렵다. 실시간 알림은 **연결을 여는 시간**만 측정한다. 연결한 뒤 개별 알림이 도착하기까지 걸린 시간은 따로 확인한다.

## 예시 2. 내 요청 한 건만 503으로 실패했다

브라우저 개발자 도구의 네트워크 탭에서 실패한 요청을 고른다. 응답 헤더의 `X-Request-Id` 32자리를 [요청 추적 화면](https://cog-monitor.duckdns.org/d/erp-logs)에 붙여 넣고 Enter를 누른다.

`503 · GET item · 42 ms · green`이면 Gateway의 green 슬롯에서 부품 조회 경로를 선택하고 42ms 뒤 503 응답을 시작한 것이다. 요청이 부품 서비스까지 전달됐는지는 이 한 줄만으로 알 수 없다. 같은 시각의 Redis 상태와 Gateway·부품 서비스의 경고, 예외 유형을 확인한다. 두 서비스에서 서로 다른 슬롯이 실행될 수 있다.

기록이 없다면 먼저 조회 범위와 **최근 2분 수집 횟수**, **수집 누락 가능성이 있는 구간**을 확인한다. [로그 수집기](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/logs/README.md)는 허용한 항목만 전송하고 처리량을 제한한다. Loki에서 최근 24시간을 검색할 수 있다.

> 제보할 때는 한국 시각, 요청 방식과 경로, 응답 상태, 오류 코드, 요청 ID를 전달한다. 인증 토큰이나 쿠키가 담긴 헤더 전체는 공유하지 않는다.

## 예시 3. 주문은 승인됐는데 알림이 오지 않는다

[알림 Outbox와 경보](https://cog-monitor.duckdns.org/d/erp-outbox)에서 **판매(Sales)** 항목의 연결 상태와 마지막 조회 시각을 먼저 본다. Outbox는 보낼 알림을 저장하는 테이블이다. 미연결이거나 조회에 실패했다면 대기 건수가 0으로 보여도 전송 여부를 판단할 수 없다.

| 화면에 보이는 상태 | 확인할 일 |
| --- | --- |
| 발신 대기가 늘어난다 | 주문 승인은 판매 전송기부터 확인한다. 발주 확정은 구매, 재고 부족은 재고 전송기를 본다. 대기 건수에는 재시도 중인 건도 포함된다. |
| 대기가 0인데 알림이 없다 | 판매 DB의 `notification_outbox`에서 주문번호(`source_id`)와 `event_type = 'SO_APPROVED'`를 함께 확인한다. 기록이 없으면 승인 시각의 PostgreSQL 경고를 확인한다. 이벤트가 기록되지 않으면 전송기가 재시도할 수 없다. |
| 해당 주문의 `SO_APPROVED`가 `SENT`다 | 알림 서비스가 요청을 받았다. 이벤트 ID와 수신자 사번으로 주문자의 알림함에 기록됐는지 확인한다. |
| 재시도 또는 최종 실패가 늘어난다 | 알림 서비스의 응답과 발신 측 시도 횟수(`attempt_count`)와 마지막 오류(`last_error`)을 비교한다. 다시 보내기 전 [중복 판정 방식](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/notification-retry)을 확인한다. |
| 인앱 전달 실패가 늘어난다 | 알림 서비스가 요청을 받은 뒤 처리한 내역을 확인한다. 과거 실패 이력이 남아 있을 수 있다. |

## 어떤 도구가 무엇을 확인할까?

```mermaid
flowchart LR
    U["팀원"] -->|"HTTPS"| G["Grafana"]
    G -->|"수치 조회"| P["Prometheus"]
    G -->|"요청 ID 검색"| L["Loki"]
    P -->|"점검"| S["Gateway · 공개 서비스 · Outbox"]
    P -->|"자원 조회"| E["Node Exporter · cAdvisor"]
    A["Alloy"] -->|"허용된 항목만 전달"| L
    P -->|"경보 판정"| M["Alertmanager"]
    M --> T["SNS 이메일"]
    C["AWS CloudWatch"] --> B["EventBridge"]
    B --> T
    W["개발 서버 외부의 AWS Lambda"] -->|"HTTPS와 EC2 상태"| H["ERP · Grafana · Jenkins"]
    W -->|"백업 상태와 점검 완료 신호"| C
    W -->|"장애와 복구"| T
```

- [Prometheus](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/prometheus/prometheus.yml)는 개발 서버에서 기본 15초마다 수치를 수집한다. [내부 Nginx](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/nginx/nginx-metrics.conf)가 실제 요청을 받는 Gateway의 지표를 전달한다. [Redis 점검](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/api-gateway/src/main/java/erp/gateway/auth/BlocklistProbe.java)은 직원이 접속하지 않아도 조회 권한을 확인한다.
- [Blackbox Exporter](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/prometheus/probes.yml)는 공개 주소로 여섯 서비스의 상태를 확인한다. 리다이렉트 없이 4초 안에 HTTP 200과 `"status":"UP"`을 함께 받아야 통과한다.
- Node Exporter는 개발 EC2 자원을, cAdvisor는 컨테이너 자원을 확인한다. cAdvisor에 Docker 소켓을 연결하지 않는다. 컨테이너 CPU는 코어 하나를 모두 사용하면 100%이므로 여러 코어를 쓰면 100%를 넘을 수 있다.
- [Jenkins 수집기](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/collectors/jenkins-metrics.py)는 1분마다 완료한 빌드와 서버 자원 요약을 AWS Systems Manager(SSM)에 기록한다. 빌드 로그와 실행 매개변수는 복사하지 않는다. RDS 지표는 CloudWatch에서 읽는다. 최근 변경이 모든 화면에 동시에 표시되지는 않는다.

## 로그인은 되는데 사용자 목록만 안 열린다면

[API 성능](https://cog-monitor.duckdns.org/d/erp-api)에서 **마지막 업무 점검** 시각을 먼저 본다. [업무 점검기](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/collectors/business-probe.py)는 10분마다 전용 계정 두 개로 로그인하고 실제 데이터를 조회한다. 배포가 진행 중이면 점검을 한 번 건너뛸 수 있다.

| 화면에 표시되는 항목 | 확인하는 동작 |
| --- | --- |
| `profile_login` → `profile` | 일반 직원의 로그인과 내 정보 조회. 로그인한 사번, 역할과 계정 상태까지 확인한다. |
| `admin_login` → `users` | 관리자로 로그인하고 사용자 20명씩 보는 첫 페이지의 응답 구조를 확인한다. |
| `item` · `notification` | 부품과 알림 목록의 첫 페이지, 항목과 페이지 정보가 맞는지 확인한다. |

관리자 로그인은 성공했는데 `users`만 실패했다면 사용자 목록의 응답과 같은 시각의 Auth 로그를 먼저 비교한다. 두 항목이 모두 보이지 않으면 마지막 점검 시각을 확인한다. 자격 증명이 거부되면 계정 잠금을 피하기 위해 자동 로그인을 보류한다. 이때 후속 조회가 생략되므로 결과가 없는 항목을 성공으로 해석하지 않는다.

## 경보가 왔을 때

[Prometheus 경보](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/prometheus/alerts.yml)는 Alertmanager를 거쳐 SNS 구독을 확인한 이메일로 전송한다. [알림 화면](https://cog-monitor.duckdns.org/d/erp-outbox)에서 현재 경보와 해제 이력을 확인한다.

| 대표 조건 | 경보가 켜지기까지 조건이 유지되는 시간 |
| --- | --- |
| 업무 API 점검 실패 | 같은 항목 2회 연속. 정상 주기라면 발생 후 약 10~20분 |
| 업무 점검 결과가 25분 넘게 갱신되지 않음 | 2분 |
| 경로별 최근 5분 100건 이상에서 p95가 1초 또는 p99가 2.5초 초과 | 3분 |
| Redis 메모리 또는 연결 사용률 80% 이상 | 5분 |
| Redis 연결 거부, 메모리 부족 오류, 키 강제 제거 증가 | 최근 5분 내 증가 확인 |
| Gateway 지표 수집 실패 또는 서비스 상태 확인 실패 | 1분 |
| Redis 조회 실패 또는 Gateway 지표 중 Redis 결과만 누락 | 45초 |
| 같은 경로 그룹에서 최근 5분간 5xx가 3건 이상 | 30초 |
| Outbox 대기 10건 이상 또는 가장 오래된 대기가 5분 이상 | 2분 |
| 재시도 중인 건이 있음 | 5분 |
| 최종 발신 실패 또는 인앱 전달 실패가 있음 | 1분 |

**개발 EC2가 멈추면 Grafana와 Prometheus도 함께 멈춘다.** 두 화면이 열리지 않으면 AWS 콘솔에서 실행 상태와 [CloudWatch 경보](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/dev-operations)를 확인한다. 예약 종료로 수집이 끊겨도 경보가 해제될 수 있다. 복구 여부는 서버가 실행 중일 때 같은 요청을 다시 보내 확인한다.

### 모니터링도 정상인지 확인한다

- [서버 자원](https://cog-monitor.duckdns.org/d/erp-infra)에서 외부 HTTPS와 인증서 남은 기간을 확인한다. 만료 14일 이하부터 갱신 일정을 살피고, 7일 이하이거나 HTTPS 검사가 실패하면 [인증서 갱신 절차](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/certificate-renewal)를 확인한다.
- Jenkins가 실행 중인데 지표가 사라지면 Jenkins의 게시 타이머와 개발 서버의 수집 타이머를 각각 확인한다. 마지막으로 관측한 디스크 사용량은 현재 값과 다를 수 있다.
- Loki에서 로그를 찾지 못하면 **마지막 로그 점검 이후**와 Alloy 상태를 본다. 평소 요청이 적어도 수집기가 남기는 점검 기록은 계속 도착해야 한다.
- [컨테이너](https://cog-monitor.duckdns.org/d/erp-containers)에서 자동 재시작과 메모리 부족 종료를 나눠 본다. 배포로 교체된 새 컨테이너는 같은 컨테이너의 반복 재시작으로 세지 않는다.
- 알림이 오지 않으면 **장애 메일 전달 실패**와 SNS 콘솔을 확인한다. Alertmanager가 SNS에 보내지 못한 경우와 SNS가 수신처에 전달하지 못한 경우를 구분한다. 같은 메일 경로에 장애가 있으면 그 사실을 알리는 메일도 받을 수 없다.

## 어디까지 기록이 남을까?

[개발 서버 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/stack/compose.yaml)에서 Prometheus 보존 시간을 48시간으로 정했다. 저장한 데이터 블록의 합이 450MB에 도달하면 이전 기록이 더 일찍 정리될 수 있다. 요청 로그는 [별도 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/logs/loki.yaml)으로 24시간 보관한다. 장애 시각과 요청 ID를 먼저 기록해 둔다.

모니터링 도메인에서는 [Nginx](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/nginx/nginx-grafana.conf)가 HTTPS 요청을 Grafana에만 전달한다. Prometheus와 Loki는 서버 내부에서 조회한다. Grafana 인증서는 [개발 API와 같은 타이머](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/certificate-renewal)로 갱신한다.

## 개발 서버에서 확인한 결과

### 2026년 12월 16일 외부 감시와 업무 점검 추가 후

| 확인 범위 | 개발 환경에서 본 결과 |
| --- | --- |
| 화면과 지표 | Grafana 8개 대시보드 72개 패널, Prometheus 수집 대상 11개 정상. 기록 규칙과 경보 규칙을 합쳐 39개다. |
| 업무 API | 전용 계정 2개 로그인과 조회 4개가 모두 성공했다. |
| 모니터링 자체 점검 | Loki, Alloy, Alertmanager, SNS 통계, Docker 5개 점검과 공개 주소 3곳의 TLS 검사를 통과했다. |
| 서버 외부 | AWS Lambda가 ERP·Grafana·Jenkins 접속을 확인했다. CloudWatch 경보는 10개다. |
| 메일 | 훈련용 장애와 복구 메일을 한 번씩 보냈다. SNS에서 전달 성공 2건을 확인했다. 실제 서버를 중단하거나 수신자의 받은편지함을 열지는 않았다. |
| Redis | 점검 순간 메모리 사용률은 약 0.94%, 점검용 연결을 포함해 연결 4개였다. 시각에 따라 달라질 수 있다. |

[서비스별 DB 연결 실험](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/db-pool-comparison) · [자동 백업과 월간 복원 검증](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/dev-operations) · [외부 감시 코드](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/67) · [업무 점검과 경보 코드](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/69)

### 2026년 12월 16일 외부 감시 추가 전의 배포 검증

[모니터링 확대](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/64)와 [상태 검사 보완](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/65)을 개발 서버에 반영했다.

| 무엇을 확인했나 | 확인 결과 |
| --- | --- |
| 화면과 실제 지표 | Grafana에서 대시보드 8개와 패널 52개를 불러왔다. Prometheus 수집 대상 11개가 모두 정상이었다. |
| 응답 지연과 배포 시점 | [Gateway 배포 43번](https://cog-jenkins.duckdns.org/job/erp-dev-release/43/)에서 그린에서 블루로 전환했다. 전환 확정 시각과 7개 라우트의 p95·p99가 수집됐다. 검증 요청만으로 서비스 성능을 판단할 수는 없다. |
| 요청 추적 | 일반 직원으로 내 정보를 조회한 뒤 응답 헤더의 요청 ID로 Loki에서 같은 요청을 찾았다. 응답은 200이었고 기록에는 토큰과 응답 본문이 없었다. |
| 업무 기능 | 일반 직원의 내 정보, 관리자의 사용자 목록과 구매·부품·재고·판매·알림 목록이 모두 검증을 통과했다. |
| 장애 알림 | CloudWatch 경보 9개와 EventBridge 규칙 2개를 확인했다. 모의 이벤트로 장애와 해제 규칙을 대조했다. 이번 점검에서 실제 장애 이메일을 발송하지 않았다. |
| 발신 Outbox | 구매와 재고가 모두 **미연결**로 표시됐다. 이 화면으로 두 서비스의 적체 여부를 판단할 수 없다. 인앱 전달 실패는 점검 당시 0건이었다. |

### 2026년 12월 15일 HTTPS 접속 검증

2026년 12월 15일 [모니터링 구축](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/59)과 [HTTPS 적용](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/61) 후 확인한 기록이다.

| 검증 항목 | 결과 |
| --- | --- |
| 접속 | 포트 포워딩을 종료하고 브라우저에서 로그인 화면을 열었다. HTTP 요청은 HTTPS로 이동했다(308). |
| 로그인과 로그아웃 | 팀원 계정 4개와 서버 관리자 계정 1개로 각각 패널 9개를 확인했다. 로그아웃한 세션으로 사용자 정보를 요청하면 401을 반환했다. |
| 서비스와 접근 범위 | 6개 서비스가 모두 정상으로 표시됐다. 외부에서 모니터링 도메인의 `/metrics`와 `/api/v1/query`를 호출하면 404를 반환했다. |
| 인증서 | `erp-cert-renew.timer`가 활성화돼 있었고 Grafana 인증서 갱신 모의 실행을 통과했다. |

[설치·HTTPS 설정 명령](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/README.md) · [배포 후 점검 스크립트](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/stack/verify.sh) · [개발 서버 운영 문서](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/reference-notes)
