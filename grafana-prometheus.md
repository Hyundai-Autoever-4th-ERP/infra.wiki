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

## 느린 요청이나 오류 한 건을 찾는 방법

1. **발생 시각을 맞춘다.** 같은 시간대의 경로별 초당 요청 수와 응답 시작까지 걸린 평균 시간, 상태 코드별 오류(4xx·5xx)를 비교한다. 세 패널은 최근 5분을 기준으로 계산한다. 요청이 없으면 평균 시간은 비어 있을 수 있다.
2. **어디까지 느려졌는지 본다.** 서비스별 상태 확인 소요 시간과 Gateway의 CPU 사용률, 자바 실행 환경(JVM)의 메모리 사용량을 함께 본다. 두 자원 패널은 Gateway 프로세스만 보여 준다. EC2 전체 부하는 서버에서 따로 확인한다.
3. **요청 한 건을 로그와 연결한다.** 브라우저 개발자 도구의 네트워크 탭에서 실패한 `/api/` 요청을 선택한다. 응답 헤더의 `X-Request-Id`를 복사해 Gateway 로그의 `requestId`로 찾는다. [Gateway](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/api-gateway/src/main/java/erp/gateway/RequestTraceFilter.java)는 여러 URL을 같은 경로 그룹으로 묶어 집계하므로 그래프만으로 개별 요청을 구별하기 어렵다.

**실시간 알림이 느릴 때는** 응답 시간 그래프만으로 판단하기 어렵다. Gateway는 알림 연결을 열고 응답을 시작할 때까지만 잰다. 연결을 유지하는 동안 개별 알림이 도착하기까지 걸린 시간은 여기에 포함되지 않는다.

> **제보할 때** 한국 시각, 요청 방식과 경로, 응답 상태, 오류 코드, `X-Request-Id`를 전달한다. 인증 토큰이나 쿠키가 포함된 요청 헤더 전체는 공유하지 않는다.

## 지표는 어디서 올까?

Grafana는 그래프를 보여 주고 Prometheus는 15초마다 측정값을 수집해 저장한다. 아래 화살표는 요청을 보내는 방향이다.

```mermaid
flowchart TD
    B["팀원 브라우저"] -->|"HTTPS"| N["Nginx · cog-monitor.duckdns.org"]
    N --> G["Grafana · 대시보드"]
    G -->|"저장된 지표 조회"| P["Prometheus"]
    P -->|"내부 Nginx로 지표 요청"| A["현재 요청을 받는 Gateway"]
    A -->|"차단 키 조회 점검"| R["Redis"]
    P -->|"상태 점검 요청"| X["Blackbox Exporter"]
    X -->|"공개 HTTPS 주소로 호출"| S["6개 서비스의 상태 확인 API"]
```

- **배포로 Gateway가 바뀌면** [지표 수집용 Nginx](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/nginx-metrics.conf)가 외부 요청과 같은 슬롯 설정을 읽는다. 블루·그린 [전환이나 복구](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback) 직후에도 실제 요청을 받는 쪽에서 `/actuator/prometheus`를 읽는다.
- **직원이 접속하지 않아도** [Gateway 점검 코드](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/api-gateway/src/main/java/erp/gateway/BlocklistProbe.java)가 15초 간격으로 `EXISTS blocked:infra-check`를 실행한다. 키가 없어도 명령이 성공하면 정상이다. 실제 계정을 정지하거나 테스트 키를 쓸 필요가 없다.
- **공개 주소 점검은** [Blackbox Exporter](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/probes.yml)가 개발 서버에서 `https://cog-erp.duckdns.org/health/{서비스명}`을 호출한다. [점검 대상](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/prometheus.yml)은 Auth, Item, Inventory, Procurement, Sales, Notification이다. 리다이렉트 없이 4초 안에 HTTP 200과 `"status":"UP"`을 함께 받아야 통과한다.

<details>
<summary>운영자가 Prometheus에서 세 패널의 원본 값을 확인하려면</summary>

- `up{job="gateway"}`가 1이면 Prometheus가 Gateway의 지표를 읽는 데 성공했다.
- `erp_blocklist_available`이 1이면 Gateway가 Redis 조회에 성공했다. 이 값으로 특정 직원의 정지 여부를 알 수는 없다.
- `probe_success{job="service"}`는 서비스별 점검 결과를 보여 준다. `instance`가 서비스 이름이고 0은 점검 실패다.

</details>

## 경보는 언제 켜질까?

Prometheus가 [네 가지 규칙](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/alerts.yml)을 15초마다 평가한다. 조건이 아래 시간 동안 유지되면 경보가 활성화된다. 운영자는 [내부 접속 절차](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/README.md)에 따라 Prometheus의 `/alerts`에서 확인한다. 외부 메신저로 자동 발송하지는 않는다.

| 감지하는 상황 | 지속 시간 |
| --- | --- |
| Gateway 지표 수집이 실패하거나 수집 상태 자체가 사라짐 | 1분 |
| Redis 조회 실패 또는 Gateway 수집이 정상인데 Redis 지표만 누락됨 | 45초 |
| 특정 서비스의 상태 점검 실패 또는 점검 결과 수집 실패 | 1분 |
| 같은 Gateway 경로 그룹에서 최근 5분간 5xx 오류 합계가 3건 이상 | 30초 |

**첫 실패와 경보 발생 사이에는 시차가 있다.** [Redis 경보 테스트](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/test-rules.yml)는 시작 15초 뒤에 첫 실패를 넣었다. 45초 시점에는 실패가 30초 동안 이어져 아직 경보가 없었다. 60초 시점에 경보가 켜졌고 75초 시점에 조회가 성공하자 해제됐다.

## 왜 개발 서버에 함께 설치했을까?

개발 중에는 장애 직전의 요청과 배포 전후의 변화를 주로 살핀다. 별도 서버 비용을 줄이기 위해 기존 개발 EC2에 세 도구를 함께 설치했다. [컨테이너 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/compose.yaml)에서 세 도구의 자원 상한을 합쳐 메모리 640 MiB, CPU 0.7코어로 제한했다. Prometheus는 지표를 최대 48시간 보관하며 저장한 데이터 블록의 합계가 목표 용량인 180 MB에 도달하면 더 일찍 정리될 수 있다. 쓰기 로그와 수집 중인 데이터에도 별도 공간이 든다.

**개발 EC2가 멈추면 Grafana도 함께 멈춘다.** API와 대시보드가 모두 열리지 않으면 EC2 실행 상태부터 확인한다. 서버 자체의 중단을 감지하려면 외부에서 별도로 점검해야 한다.

## 어떻게 설치하고 공개 범위를 정했을까?

1. **수집 설정부터 확인한다.** [로컬 검사](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/ci/check-monitoring.sh)로 Compose, Prometheus 경보 규칙, 서비스 점검 설정과 Nginx 구성을 검사한다. 같은 버전의 Gateway 배포와 슬롯 전환을 먼저 끝낸다.
2. **세 도구를 함께 띄운다.** [설치 스크립트](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/activate.sh)는 기존 데이터 볼륨을 유지한 채 모니터링 컨테이너를 다시 만든다. Grafana가 시작할 때 저장소에 정의한 [Prometheus 연결](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/provisioning/datasources/prometheus.yaml)과 [대시보드](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/provisioning/dashboards/erp.yaml)를 읽는다.
3. **Grafana만 HTTPS로 연다.** 팀원은 대시보드에서 필요한 지표를 볼 수 있어 Prometheus의 조회 API와 수집 경로, Blackbox Exporter는 서버 내부에 뒀다. [Nginx](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/nginx-grafana.conf)가 로그인과 대시보드 요청을 Grafana에 전달한다. Grafana 전용 인증서는 [개발 API와 같은 타이머](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/certificate-renewal)로 갱신한다.

## 개발 서버에서 확인한 결과

2026년 12월 15일 [모니터링 구축](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/59)과 [HTTPS 적용](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/61) 후 확인한 기록이다.

| 검증 항목 | 결과 |
| --- | --- |
| 접속 | 포트 포워딩을 종료하고 브라우저에서 로그인 화면을 열었다. HTTP 요청은 HTTPS로 이동했다(308). |
| 로그인과 로그아웃 | 팀원 계정 4개와 서버 관리자 계정 1개로 각각 패널 9개를 확인했다. 로그아웃한 세션으로 사용자 정보를 요청하면 401을 반환했다. |
| 서비스와 접근 범위 | 6개 서비스가 모두 정상으로 표시됐다. 외부에서 모니터링 도메인의 `/metrics`와 `/api/v1/query`를 호출하면 404를 반환했다. |
| 인증서 | `erp-cert-renew.timer`가 활성화돼 있었고 Grafana 인증서 갱신 모의 실행을 통과했다. |

[설치·HTTPS 설정 명령](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/README.md) · [배포 후 점검 스크립트](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/verify.sh) · [개발 서버 운영 문서](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/reference-notes)
