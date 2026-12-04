# 부품·알림 개발과 배포 기록

### [알림 중복 접수](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/notification-retry)

같은 주문 승인 이벤트를 두 번 보내면 직원의 알림함에는 몇 건이 남을까? 수신자가 같을 때와 다를 때의 결과를 비교했다.

### [배포 판정과 복구](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback)

빈 알림 목록을 받고도 배포는 성공할 수 있다. 반대로 직전 버전이 정상으로 돌아와도 이번 빌드는 실패로 남는다. Jenkins 로그에서 두 경우를 구분하는 방법을 담았다.

### 부품 조회 시 참고

목록에서 사용 중인 부품만 보려면 `active=true`, 중단한 부품만 보려면 `active=false`를 쓴다. 생략하면 두 상태가 모두 조회된다. 품번으로 상세 조회하면 사용을 중단한 뒤에도 기록을 확인할 수 있다. [부품 API 통합 테스트](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/blob/1ddcb4dd8f64f47213404815a508626755aff697/src/test/java/erp/item/integration/ItemApiIntegrationTest.java#L53-L79)

---

[이전 운영 기록과 EKS 시연 준비](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/reference-notes)
