# 현대파츠 ERP 인프라 개발 기록

지점 직원이 판매 요청서를 작성하면 Sales가 Item에서 부품을 조회한다. 두 서비스 중 하나를 배포하는 동안에도 팀원들은 같은 주소로 API를 호출한다. 이 위키에는 그 요청이 어디를 거치는지, 배포가 성공했는지 어떻게 확인하는지, 연동 중 만난 문제를 어떻게 풀었는지를 담았다.

[인프라 README](https://github.com/Hyundai-Autoever-4th-ERP/infra#readme) · [통합 Swagger](https://cog-erp.duckdns.org/swagger-ui/index.html) · [API 기본 주소](https://cog-erp.duckdns.org) · [Jenkins](https://cog-jenkins.duckdns.org/)

## 서비스 구조와 연동

- **[개발 서버 서비스 흐름도](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-architecture)** — 브라우저에서 Gateway를 거치는 요청과 서비스끼리 내부 Nginx를 통해 주고받는 요청을 그림으로 따라간다.
- **[RestClient로 다른 서비스 호출하기](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-architecture#서비스-간-동기-http-호출은-restclient로)** — Sales의 부품 일괄 조회 코드를 예시로 내부 주소, 토큰 전달, 타임아웃과 오류 처리를 확인한다.

## 기술 회고와 운영 기록

| 부품·알림 개발 | 배포·운영 |
| --- | --- |
| **[로그인은 됐는데 부품 API는 왜 거절할까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-auth-token)**<br>부품 조회에서 401이 발생하면 어느 슬롯의 로그를 볼까? 단가 수정에서 403이 발생하면 어떤 권한을 확인할까? | **[새 슬롯으로 언제 전환하고, 언제 되돌릴까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback)**<br>후보 슬롯의 응답부터 공개 HTTPS 경로까지 확인하는 순서와 배포 중단 시 복구 절차를 살펴본다. |
| **[사용을 중단한 부품은 어디에서 보일까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-deactivation)**<br>같은 품번을 목록과 상세에서 조회해 보고, 목록의 <code>active=true</code> 조건이 결과를 어떻게 바꾸는지 비교한다. | **[Jenkins는 왜 같은 Gradle 파일을 다시 받았을까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gradle-cache)**<br>빌드 컨테이너를 지운 뒤에도 다음 빌드에서 다운로드를 재사용하도록 캐시를 분리했다. |
| **[같은 주문 승인 이벤트가 두 번 도착하면?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/notification-retry)**<br>같은 직원에게 재전송한 알림과 다른 직원에게 보낸 알림을 이벤트 ID와 수신자 사번으로 구분한다. | **[서버를 켰는데 인증서 갱신은 왜 기다릴까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/certificate-renewal)**<br>갱신 타이머가 실행된 시각과 Certbot이 실제로 갱신을 확인한 시각이 달랐던 이유를 짚어본다. |

[개발 EC2 운영 기록 모음](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/reference-notes) · [팀 인프라·배포 가이드](https://app.notion.com/p/4246da9ae26a8155865dc26bada91738)
