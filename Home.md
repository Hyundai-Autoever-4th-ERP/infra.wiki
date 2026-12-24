# 현대파츠 ERP 인프라

지점 직원이 부품을 조회하면 어떤 서버를 거칠까? 새 버전을 배포하는 동안에도 같은 주소에서 조회할 수 있는 이유는 뭘까? 개발 서버에서 확인한 동작과 그 구성을 선택한 이유를 정리했다.

[통합 Swagger](https://cog-erp.duckdns.org/swagger-ui/index.html) · [Jenkins](https://cog-jenkins.duckdns.org/) · [Grafana 대시보드](https://cog-monitor.duckdns.org/d/erp-dev) · [로컬 실행과 배포 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra#readme) · [팀 인프라·배포 가이드](https://app.notion.com/p/4246da9ae26a8155865dc26bada91738)

> **[배포가 멈췄을 때](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/jenkins-deployment-recovery)** — Jenkins가 대기를 끝내도 서버에서는 배포가 진행 중일 수 있다. 다시 실행하기 전에 마지막 로그를 확인한다.
>
> **[운영 문서](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/reference-notes)** — 증상별 확인 순서와 담당자에게 전달할 정보를 찾는다.

## 처음 읽는 순서

1. **[개발 서버 한눈에 보기](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-architecture)** — 부품 조회 요청이 화면에서 서비스까지 가는 길을 그림으로 본다.
2. **[부품 조회와 배포 흐름](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/infrastructure-walkthrough)** — 같은 주소로 들어오는 요청을 새 버전으로 넘기는 과정을 따라간다.
3. **[계정 정지 후 내 정보 조회](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-suspended-account)** — 계정을 정지해도 내 정보가 계속 보였던 이유를 살펴본다.

## 멘토링에서 이어진 질문들

로그인 한 건이 어느 서버로 가는지부터 따라갔다. 서버를 한 대씩 꺼 본다고 가정하니 마지막에는 같은 주문이 두 번 저장되는지까지 질문이 이어졌다. 각 글에서 설명용 예시와 현대파츠에서 확인한 결과를 구분했다.

| 글 | 이 글에서 다루는 질문 |
| --- | --- |
| [로그인 한 번과 인증 서버 세 대](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/sso-login-flow) | 한 번 로그인하면 다른 서비스도 어떻게 알아볼까? Apache와 WAS, Redis, GitLab은 각각 언제 등장할까? |
| [VIP와 로드밸런서 장애 전환](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/load-balancer-failover) | 상대가 꺼졌을 때와 신호만 끊겼을 때를 어떻게 구분할까? 두 대가 다 살아 있으면 누가 결정할까? |
| [여러 로드밸런서로 가는 길](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/active-active-routing) | 세 대가 모두 요청을 받는다면 맨 앞에 또 한 대를 둬야 할까? 같은 IP로 오는 연결은 누가 나눌까? |
| [TCP 재전송과 알림 재연결](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/tcp-failover) | 알림 연결이 끊기면 로그인도 풀릴까? 102번 데이터를 다시 보내면 두 번 처리될까? |
| [주문 중복과 Redis 분산 락](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/idempotency-and-locks) | 두 서버가 같은 주문을 동시에 받으면 어떻게 할까? DB에서 중복을 막는데 왜 작업을 잠글까? |

## 업무 시나리오 테스트

| 문서 | 진행 상태 | 주요 내용 |
|---|---|---|
| [통합·인수 테스트 결과](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/integration-acceptance-test) | 개발 서버 검증 완료 | 구매·판매 처리 순서, 단계별 재고, 예외 응답, 알림 8종의 예상·실제 수신 건수 |
| [업무 시나리오 부하 테스트 계획](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/business-load-test-plan) | 계획 | 전용 환경 구성안, 동시 승인·중복 요청, 250명 부하 단계, 통과·중단 기준 |
| [업무 시나리오 부하 테스트 결과](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/business-load-test-results) | 250명 교차 검증 완료 | 전체 업무 API p95 12.7% 단축, 주문번호 충돌 16건 → 0건, [이전 기록에서 응답 시간이 늘어난 이유](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/business-load-test-results#이전-기록에서는-왜-느려졌을까) |

## 인증과 계정 정지

| 글 | 이 글에서 다루는 질문 |
| --- | --- |
| [부품 API의 401과 403](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-auth-token) | 로그인했는데 부품 조회나 단가 수정이 거절될 때 무엇을 확인할까? |
| [헬스체크 UP과 업무 요청 503](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-health) | 상태 점검이 정상인데 유효한 토큰으로 부품을 조회하면 왜 503이 나올까? |
| [Auth와 Gateway의 Redis 권한](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-acl) | 계정 정지 정보를 기록하는 쪽과 읽는 쪽의 권한을 왜 나눴을까? |
| [V1·V2 부하와 차단 시간 비교](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-blocklist-benchmark) | 토큰 만료를 기다릴 때와 요청마다 Redis를 조회할 때 차단 시간과 부하는 어떻게 달라질까? |

## 서비스 연동

| 글 | 이 글에서 다루는 질문 |
| --- | --- |
| [RestClient 호출 예제](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-architecture#서비스-간-동기-http-호출은-restclient로) | 판매 서비스는 부품 정보를 어떻게 요청하고 얼마나 기다릴까? |
| [사용 중단 부품 조회](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-deactivation) | 사용을 중단한 부품이 목록에 계속 보이는 이유는 뭘까? |
| [알림 재전송과 중복 판정](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/notification-retry) | 같은 주문 승인 이벤트를 다시 보내면 알림도 두 번 갈까? |
| [부품 검색과 알림 조회 실험](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-notification-benchmark) | 데이터 10만 건에서 부품 검색과 읽지 않은 알림 조회는 얼마나 빨라졌을까? |

## 모니터링과 배포

| 글 | 이 글에서 다루는 질문 |
| --- | --- |
| [Grafana와 Prometheus로 장애 찾기](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/grafana-prometheus) | 여러 API가 느려지거나 오류가 늘면 어느 패널부터 볼까? |
| [DB 유휴 연결을 60개에서 12개로 줄인 실험](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/db-pool-comparison) | 배포 중 DB 연결이 부족해지는 이유와 연결 수를 줄인 뒤의 응답 시간은? |
| [개발 서버 디스크와 DB 복구](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/dev-operations) | 공간 부족으로 배포가 멈추거나 공유 DB에서 데이터가 사라지면 어떻게 복구할까? |
| [블루·그린 전환과 복구](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback) | 어느 버전이 응답하는지 어떻게 확인하고 언제 이전 버전으로 되돌릴까? |
| [HTTPS 인증서 갱신](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/certificate-renewal) | 서버를 다시 켰는데도 인증서 만료일이 그대로인 이유는 뭘까? |

## 빌드

| 글 | 이 글에서 다루는 질문 |
| --- | --- |
| [Jenkins 디스크 부족](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/jenkins-disk) | 실행 중인 빌드가 없는데도 빌드 노드가 오프라인이 된 이유는 뭘까? |
| [Gradle 다운로드 캐시](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gradle-cache) | Jenkins가 빌드할 때마다 같은 파일을 다시 받는 문제를 어떻게 해결했을까? |
| [동시 빌드와 CPU 제한](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/build-cache-benchmark) | 네 가지 조건을 비교한 뒤 빌드당 CPU를 0.85코어로 제한한 이유는 뭘까? |
| [재고 DB 업그레이드 검사](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/inventory-db-upgrade) | 빈 DB에서 통과한 새 버전이 기존 DB에서만 실패하는 문제를 어떻게 재현할까? |
