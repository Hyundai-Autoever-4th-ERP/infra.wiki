# 현대파츠 ERP 인프라

지점 직원이 부품을 조회할 때, 로그인한 뒤 계정이 정지됐다면 어디서 요청을 막을까? 부품 서비스가 새 버전으로 바뀌는 동안에도 같은 주소를 쓸 수 있는 이유는 뭘까? 이 위키는 팀이 개발 서버에서 직접 확인한 동작과 그 구성을 선택한 이유를 담았다.

[통합 Swagger](https://cog-erp.duckdns.org/swagger-ui/index.html) · [Jenkins](https://cog-jenkins.duckdns.org/) · [Grafana](https://cog-monitor.duckdns.org/d/erp-dev) · [로컬 실행과 배포 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra#readme) · [팀 인프라·배포 가이드](https://app.notion.com/p/4246da9ae26a8155865dc26bada91738)

> **배포가 멈췄다면** 다시 실행하기 전에 Jenkins의 마지막 로그를 [복구 절차](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/jenkins-deployment-recovery)와 대조한다. Jenkins가 대기를 끝낸 뒤에도 서버에서는 배포가 진행 중일 수 있다.

## 처음이라면 이 순서로

1. **[개발 서버 한눈에 보기](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-architecture)** — 화면에서 부품을 조회할 때 요청이 어떤 프로그램을 거치는지 그림으로 본다.
2. **[부품 조회부터 새 버전 배포까지](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/infrastructure-walkthrough)** — 직원이 쓰는 주소를 그대로 두고 서버에서 실행 중인 버전을 바꾸는 과정을 따라간다.
3. **[계정을 정지했는데 왜 내 정보는 계속 보였을까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-suspended-account)** — 같은 직원의 요청 두 건을 비교하며 어디서 접근을 막아야 하는지 살펴본다.

## 지금 겪는 문제로 찾기

| 증상 | 먼저 볼 글 |
| --- | --- |
| 여러 API가 느려지거나 오류가 늘었다 | [Grafana에서 장애 범위 좁히기](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/grafana-prometheus) |
| 로그인했는데 부품 조회나 단가 수정이 거절된다 | [401과 403을 구분하는 방법](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-auth-token) |
| 서버 상태는 정상인데 부품 조회가 503으로 실패한다 | [정상 직원의 토큰으로 확인할 것](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-health) |
| 사용을 중단한 부품이 목록에 남아 있다 | [사용 가능 여부와 검색 조건](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-deactivation) |
| 주문 승인 알림을 다시 보내도 될지 모르겠다 | [같은 알림을 두 번 보낸 결과](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/notification-retry) |
| 빌드가 없는데 Jenkins가 오프라인이다 | [디스크를 채운 Docker 빌드 캐시](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/jenkins-disk) |
| 새 버전 배포 후 어느 쪽이 응답하는지 모르겠다 | [응답 헤더로 확인하는 방법](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback) |
| 서버를 켰는데 인증서 만료일이 그대로다 | [인증서 점검 시각과 실제 갱신 시점](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/certificate-renewal) |

## 설계와 실험 기록

**로그인과 계정 정지**

- [같은 Redis를 쓰는 Auth와 Gateway의 권한을 왜 나눴을까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-acl)
- [계정 정지 후 599초 대기와 요청마다 Redis 한 번 조회, 무엇을 선택했을까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-blocklist-benchmark)

**부품과 알림**

- [10만 건에서 부품 검색과 알림 조회는 얼마나 빨라졌을까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-notification-benchmark)

**빌드와 배포**

- [빌드할 때마다 같은 라이브러리를 다시 받던 이유](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gradle-cache)
- [동시 빌드 네 가지를 비교하고 CPU를 0.85코어로 제한한 이유](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/build-cache-benchmark)
- [재고 서버를 두 번 켜도 기존 DB에서만 생기는 문제를 놓친 이유](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/inventory-db-upgrade)

[서비스 간 호출 예제](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-architecture#서비스-간-동기-http-호출은-restclient로) · [개발 서버 운영 문서 모음](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/reference-notes)
