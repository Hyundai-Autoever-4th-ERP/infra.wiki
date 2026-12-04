# 부품·알림 개발과 배포 기록

### [알림 중복 접수](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/notification-retry)

같은 직원에게 같은 이벤트를 두 번 보내도 알림은 한 건이다. 같은 주문을 다른 직원에게도 보내면 두 직원의 알림함에 한 건씩 생긴다.

### [배포 판정과 복구](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback)

목록이 비어 있어도 HTTP 200이고 `data.content`가 배열이면 조회 검사는 통과한다. 배포가 실패했다면 Jenkins 로그에서 새 이미지가 처음 실패한 단계를 찾는다. 마지막에 찍힌 복구 메시지는 직전 버전의 상태를 알려 준다.

### 부품 조회 시 참고

목록에서 사용 중인 부품만 보려면 `active=true`, 중단한 부품만 보려면 `active=false`를 쓴다. 생략하면 두 상태가 모두 조회된다. 품번으로 상세 조회하면 사용을 중단한 뒤에도 기록을 확인할 수 있다. [부품 API 통합 테스트](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/blob/1ddcb4dd8f64f47213404815a508626755aff697/src/test/java/erp/item/integration/ItemApiIntegrationTest.java#L53-L79)

---

[이전 운영 기록과 EKS 시연 준비](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/reference-notes)
