# 개발 서버 운영과 부품·알림 개발 기록

[통합 Swagger](https://cog-erp.duckdns.org/swagger-ui/index.html) · [API 기본 주소](https://cog-erp.duckdns.org) · [Jenkins](https://cog-jenkins.duckdns.org/)

### [개발 서버 서비스 흐름도](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-architecture)

브라우저에서 시작한 요청과 서비스 간 내부 호출이 각각 어떤 경로로 활성 슬롯과 DB에 도달하는지 볼 수 있다.

### [Auth 로그인은 성공했는데 왜 부품 API는 요청을 거절할까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-auth-token)

Swagger에서 부품 조회가 401이면 액세스 토큰을, 조회는 되는데 수정이 403이면 직원의 역할을 확인한다. 로컬 테스트용 토큰에서 Auth 로그인으로 전환하면서 이 두 경우를 어떻게 검증했는지 정리했다.

### [알림 중복 접수](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/notification-retry)

같은 직원에게 같은 이벤트를 두 번 보내도 알림은 한 건이다. 같은 주문을 다른 직원에게도 보내면 두 직원의 알림함에 한 건씩 생긴다.

### [배포 판정과 복구](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback)

Gateway와 업무 서비스 6개의 슬롯 전환 절차, Jenkins 중단 시 복구 방법, 12월 10일 서비스별 검증 결과를 확인할 수 있다.

---

[개발 EC2 운영 기록](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/reference-notes)
