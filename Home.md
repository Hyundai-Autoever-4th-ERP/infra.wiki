# 현대파츠 ERP 인프라 개발 기록

현대파츠 ERP는 본사와 지점이 부품 판매·구매·재고 업무를 처리하는 시스템이다. 지점 직원이 품번 두 개를 골라 판매 요청서를 작성한다고 해 보자. 직원에게는 한 번의 작업이지만, 서버에서는 판매 서비스(Sales)가 부품 서비스(Item)에 두 품번을 한꺼번에 조회한 뒤 요청서를 저장한다.

[서비스 흐름도](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-architecture) · [요청 처리와 배포 흐름 상세 해설](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/infrastructure-walkthrough) · [RestClient 연동 예시](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-architecture#서비스-간-동기-http-호출은-restclient로) · [인프라 README](https://github.com/Hyundai-Autoever-4th-ERP/infra#readme)

## 기술 회고와 운영 기록

| 부품·알림 개발 | 배포·운영 |
| --- | --- |
| **[로그인은 됐는데 부품 API는 왜 거절할까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-auth-token)**<br>부품 목록을 열 때와 단가를 바꿀 때의 오류를 비교해 인증(401)과 권한(403)을 구분한다. | **[새 슬롯으로 언제 전환하고, 언제 되돌릴까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback)**<br>직원이 쓰는 주소를 유지하면서 새 버전을 시험하고, 문제가 생기면 이전 버전으로 되돌리는 과정을 따라간다. |
| **[사용을 중단한 부품은 어디에서 보일까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-deactivation)**<br>같은 품번을 목록과 상세에서 조회해 보고, 목록의 <code>active=true</code> 조건이 결과를 어떻게 바꾸는지 비교한다. | **[Jenkins는 왜 같은 Gradle 파일을 다시 받았을까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gradle-cache)**<br>빌드 컨테이너를 지운 뒤에도 다음 빌드에서 다운로드를 재사용하도록 캐시를 분리했다. |
| **[같은 주문 승인 이벤트가 두 번 도착하면?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/notification-retry)**<br>같은 직원에게 재전송한 알림과 다른 직원에게 보낸 알림을 이벤트 ID와 수신자 사번으로 구분한다. | **[서버를 켰는데 인증서 갱신은 왜 기다릴까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/certificate-renewal)**<br>서버를 켠 뒤 언제 인증서를 점검하는지, 브라우저에서는 실제 만료일을 어디서 보는지 확인한다. |

[개발 서버 운영 문서 모음](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/reference-notes) · [팀 인프라·배포 가이드](https://app.notion.com/p/4246da9ae26a8155865dc26bada91738)
