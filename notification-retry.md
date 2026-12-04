# 같은 주문 승인 이벤트가 두 번 도착하면?

주문 승인 알림을 보낸 쪽에서 응답을 받지 못하면 같은 이벤트를 다시 보낼 수 있다. 이때 직원의 알림함에 같은 주문이 두 줄 생기면 한 건이 두 번 승인된 것처럼 보인다.

알림 서비스는 발신 서비스가 보낸 `eventId`로 재전송을 구분한다. 처음 받으면 알림과 인앱 전달 기록을 한 트랜잭션에 저장한다. 이미 받은 ID면 기존 내용과 대조한다. 내용까지 같으면 처음과 같은 접수 결과를 돌려주고, 같은 ID에 다른 내용이 들어오면 충돌로 처리한다. [이벤트 접수 코드](https://github.com/Hyundai-Autoever-4th-ERP/erp-notification/blob/f52f459316f07b2d3bb26f20df674727d4981c1a/src/main/java/erp/notification/service/NotificationService.java)

테스트에는 주문 두 건이 나온다. 같은 ID로 `SO-1` 승인 이벤트를 두 번 보내고, 수신자의 미읽음 알림이 한 건인지 확인한다. DB의 전달 기록도 한 건인지 따로 센다. 이어서 ID는 그대로 두고 주문만 `SO-2`로 바꾸면 접수가 거절돼야 한다. 이 마지막 검사 덕분에 발신 서비스가 실수로 ID를 재사용해도 두 번째 주문이 조용히 누락되지 않는다. [알림 재전송 테스트](https://github.com/Hyundai-Autoever-4th-ERP/erp-notification/blob/f52f459316f07b2d3bb26f20df674727d4981c1a/src/test/java/erp/notification/NotificationServiceTest.java)
