# 같은 주문 승인 이벤트가 두 번 도착하면?

주문을 승인한 업무 서비스가 알림 서비스에 ‘이 주문이 승인됐다’는 메시지(이벤트)를 보낸다고 하자. 알림은 이미 저장됐는데 응답을 돌려받지 못했다면, 보낸 쪽은 같은 메시지를 다시 보낼 수 있다. 이때 직원 알림함에 같은 내용이 두 줄 생길까?

**같은 이벤트를 같은 직원에게 다시 보내면 알림은 한 건만 남는다.** 중복을 판단하는 키는 `eventId`와 수신자 사번의 조합이다. 덕분에 같은 주문을 두 직원에게 알려야 할 때는 각자 한 건씩 받을 수 있다. [알림 저장·중복 판정 코드](https://github.com/Hyundai-Autoever-4th-ERP/erp-notification/blob/f52f459316f07b2d3bb26f20df674727d4981c1a/src/main/java/erp/notification/repository/NotificationRepository.java#L26-L48)

## 같은 이벤트 ID로 보냈을 때

아래 요청은 위에서부터 차례로 보낸다고 가정한다. 재전송할 때는 발생 시각도 처음과 같다.

| 보낸 이벤트 | 접수 결과 |
| --- | --- |
| 직원 A에게 주문 `SO-1` 승인 | **202** · A에게 첫 알림 생성 |
| A에게 같은 내용 재전송 | **202** · A의 알림은 여전히 한 건 |
| A에게 주문만 `SO-2`로 바꿔 전송 | **409** · `EVENT_CONFLICT`, 새 알림 없음 |
| 직원 B에게 원래 주문 `SO-1` 승인 | **202** · B에게 첫 알림 생성 |

`202`는 알림 서비스가 요청을 접수했다는 뜻이다. 처음 접수한 요청과 같은 요청을 다시 보내도 응답은 같다. 같은 키가 다시 들어오면 이벤트 종류, 원본 종류, 원본 ID, 발생 시각을 비교한다. [접수 처리](https://github.com/Hyundai-Autoever-4th-ERP/erp-notification/blob/f52f459316f07b2d3bb26f20df674727d4981c1a/src/main/java/erp/notification/service/NotificationService.java#L24-L36)

테스트는 첫 세 요청을 다룬다. 같은 내용을 두 번 접수한 뒤 미읽음 알림과 인앱 전달 기록을 각각 세어 둘 다 한 건인지 확인하고, 주문만 바꾸면 충돌하는지 검사한다. [재전송 테스트](https://github.com/Hyundai-Autoever-4th-ERP/erp-notification/blob/f52f459316f07b2d3bb26f20df674727d4981c1a/src/test/java/erp/notification/NotificationServiceTest.java#L30-L41)

## 응답을 받지 못했다면

- **시간 초과** — 이벤트 ID와 수신자, 발생 시각을 포함해 첫 요청을 그대로 다시 보낸다. 새 ID를 만들면 별도 알림이 생길 수 있다.
- **409 `EVENT_CONFLICT`** — 재시도를 멈추고 처음 보낸 주문 번호와 발생 시각 등을 대조한다. 예시의 세 번째 요청은 같은 ID로 다른 주문을 가리켜 충돌했다.

---

[위키 홈](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki) · [배포 판정과 복구](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback)
