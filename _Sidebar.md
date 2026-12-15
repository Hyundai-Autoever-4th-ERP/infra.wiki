### 현대파츠 ERP 인프라

[전체 글](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki)

**서비스 구조와 연동**

- [개발 서버 서비스 흐름도](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-architecture)
- [요청 처리와 배포 흐름 상세 해설](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/infrastructure-walkthrough)
- [RestClient 적용 가이드](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-architecture#서비스-간-동기-http-호출은-restclient로)

**부품·알림 개발**

- [부품 API의 401과 403](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-auth-token)
- [사용 중단 부품 조회](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-deactivation)
- [알림 재전송과 중복 판정](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/notification-retry)

**Gateway와 계정 정지**

- [계정 정지 후 내 정보 조회](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-suspended-account)
- [헬스체크 UP과 업무 요청 503](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-health)
- [Gateway 전용 Redis 권한](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-acl)
- [V1·V2 부하와 차단 시간 비교](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-blocklist-benchmark)

**빌드와 배포 회고**

- [Jenkins 디스크 부족](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/jenkins-disk)
- [재고 DB 업그레이드 검사](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/inventory-db-upgrade)
- [동시 빌드와 CPU 제한 실험](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/build-cache-benchmark)

**배포·운영**

- [Jenkins 배포 중단 시 복구·재시도](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/jenkins-deployment-recovery)
- [블루·그린 배포와 복구](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback)
- [Jenkins의 Gradle 캐시](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gradle-cache)
- [HTTPS 인증서 갱신](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/certificate-renewal)
- [개발 서버 운영 문서 모음](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/reference-notes)
