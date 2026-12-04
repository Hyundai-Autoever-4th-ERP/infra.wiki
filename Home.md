# 부품·알림 개발과 배포 기록

### [부품 사용 중단](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-deactivation)

중단한 품번이 검색에 보인다면 목록의 `active` 조건부터 확인한다. 품번으로 상세를 조회하면 중단된 부품도 찾을 수 있다.

### [알림 중복 접수](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/notification-retry)

같은 주문 승인 이벤트를 두 번 보내면 직원의 알림함에는 몇 건이 남을까? 수신자가 같을 때와 다를 때의 결과를 비교했다.

### [배포 판정과 복구](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback)

빈 알림 목록을 받고도 배포는 성공할 수 있다. 반대로 직전 버전이 정상으로 돌아와도 이번 빌드는 실패로 남는다. Jenkins 로그에서 두 경우를 구분하는 방법을 담았다.

---

[이전 운영 기록과 EKS 시연 준비](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/reference-notes)
