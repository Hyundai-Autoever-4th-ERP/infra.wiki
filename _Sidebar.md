### [현대파츠 ERP 인프라](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki)

[배포가 멈췄을 때](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/jenkins-deployment-recovery) · [운영 문서](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/reference-notes)

**처음 읽는 순서**

1. [개발 서버 한눈에 보기](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-architecture)
2. [부품 조회와 배포 흐름](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/infrastructure-walkthrough)
3. [계정 정지 후 내 정보 조회](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-suspended-account)

**멘토링에서 이어진 질문들**

1. [로그인 한 번과 인증 서버 세 대](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/sso-login-flow)
2. [VIP와 로드밸런서 장애 전환](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/load-balancer-failover)
3. [여러 로드밸런서로 가는 길](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/active-active-routing)
4. [TCP 재전송과 알림 재연결](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/tcp-failover)
5. [주문 중복과 Redis 분산 락](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/idempotency-and-locks)

**업무 시나리오 테스트**

- [통합·인수 테스트 결과](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/integration-acceptance-test)
- [업무 시나리오 부하 테스트 계획](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/business-load-test-plan)
- [업무 시나리오 부하 테스트 결과](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/business-load-test-results)

**인증과 계정 정지**

- [부품 API의 401과 403](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-auth-token)
- [헬스체크 UP과 업무 요청 503](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-health)
- [Auth와 Gateway의 Redis 권한](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-acl)
- [V1·V2 부하와 차단 시간 비교](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-blocklist-benchmark)

**서비스 연동**

- [RestClient 호출 예제](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-architecture#서비스-간-동기-http-호출은-restclient로)
- [사용 중단 부품 조회](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-deactivation)
- [알림 재전송과 중복 판정](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/notification-retry)
- [부품 검색과 알림 조회 실험](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-notification-benchmark)

**모니터링과 배포**

- [Grafana와 Prometheus로 장애 찾기](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/grafana-prometheus)
- [DB 유휴 연결을 60개에서 12개로 줄인 실험](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/db-pool-comparison)
- [개발 서버 디스크와 DB 복구](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/dev-operations)
- [블루·그린 전환과 복구](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback)
- [HTTPS 인증서 갱신](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/certificate-renewal)

**빌드**

- [Jenkins 디스크 부족](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/jenkins-disk)
- [Gradle 다운로드 캐시](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gradle-cache)
- [동시 빌드와 CPU 제한](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/build-cache-benchmark)
- [재고 DB 업그레이드 검사](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/inventory-db-upgrade)
