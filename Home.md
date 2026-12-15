# 현대파츠 ERP 인프라 개발 기록

현대파츠 ERP는 본사와 지점이 부품 판매·구매·재고 업무를 처리하는 시스템이다. 지점 직원이 품번 두 개를 골라 판매 요청서를 작성한다고 해 보자. 직원에게는 한 번의 작업이지만, 서버에서는 판매 서비스(Sales)가 부품 서비스(Item)에 두 품번을 한꺼번에 조회한 뒤 요청서를 저장한다.

## 개발 서버 둘러보기

| 서비스 구조와 연동 | 인프라와 배포 |
| --- | --- |
| **[서비스 흐름도](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-architecture)**<br>개발 서버 안에서 여섯 업무 서비스와 데이터베이스가 어떻게 연결되는지 한눈에 본다. | **[요청 처리와 배포 흐름 상세 해설](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/infrastructure-walkthrough)**<br>부품 조회 요청 한 건과 새 버전 배포 한 건을 그림과 실제 설정 파일로 따라간다. |
| **[RestClient 연동 예시](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-architecture#서비스-간-동기-http-호출은-restclient로)**<br>판매 서비스가 부품 서비스에 품번 두 개를 한 번에 조회하는 코드를 살펴본다. | **[인프라 README](https://github.com/Hyundai-Autoever-4th-ERP/infra#readme)**<br>개발 서버 구성과 API 문서, Jenkins 접속 주소를 확인한다. |

## Gateway에서 계정 정지를 확인하며

- [계정을 정지했는데 왜 내 정보는 계속 조회될까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-suspended-account) — 같은 토큰으로 부품 조회는 403, 내 정보 조회는 200이 나온 이유
- [Gateway가 UP인데 부품 조회는 왜 503일까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-health) — Redis를 멈추고 두 슬롯에서 비교한 세 가지 요청
- [같은 Redis를 사용하면서 권한은 어떻게 분리할까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-acl) — Gateway가 차단 키의 존재 여부만 확인하도록 설정한 과정
- [정지 후 599초와 Redis 조회 비용](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-blocklist-benchmark) — V2와 10분 만료를 선택한 이유, 개발 서버에서 계정 정지부터 슬롯 전환·해제까지 확인한 결과

## 빌드와 배포에서 겪은 세 가지 문제

- [빌드가 0건인데 Jenkins는 왜 오프라인이 됐을까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/jenkins-disk) — 지우려던 2.68GB 이미지의 용도와 디스크를 채운 빌드 캐시
- [재고 서버를 두 번 켜 봤는데도 배포 때 놓친 것](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/inventory-db-upgrade) — 같은 버전 재기동과 이전 버전에서 넘어가는 검사의 차이
- [컴파일을 건너뛰어도 CPU는 왜 99%일까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/build-cache-benchmark) — Auth와 재고를 동시에 빌드해 비교한 네 가지 설정

## 기술 회고와 운영 기록

| 부품·알림 개발 | 배포·운영 |
| --- | --- |
| **[로그인은 됐는데 부품 API는 왜 거절할까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-auth-token)**<br>부품 목록을 열 때와 단가를 바꿀 때의 오류를 비교해 인증(401)과 권한(403)을 구분한다. | **[새 슬롯으로 언제 전환하고, 언제 되돌릴까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback)**<br>직원이 쓰는 주소를 유지하면서 새 버전을 시험하고, 문제가 생기면 이전 버전으로 되돌리는 과정을 따라간다. |
| **[사용을 중단한 부품은 어디에서 보일까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-deactivation)**<br>같은 품번을 목록과 상세에서 조회해 보고, 목록의 <code>active=true</code> 조건이 결과를 어떻게 바꾸는지 비교한다. | **[Jenkins는 왜 같은 Gradle 파일을 다시 받았을까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gradle-cache)**<br>빌드 컨테이너를 지운 뒤에도 다음 빌드에서 다운로드를 재사용하도록 캐시를 분리했다. |
| **[같은 주문 승인 이벤트가 두 번 도착하면?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/notification-retry)**<br>같은 직원에게 재전송한 알림과 다른 직원에게 보낸 알림을 이벤트 ID와 수신자 사번으로 구분한다. | **[서버를 켰는데 인증서 갱신은 왜 기다릴까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/certificate-renewal)**<br>서버를 켠 뒤 언제 인증서를 점검하는지, 브라우저에서는 실제 만료일을 어디서 보는지 확인한다. |

[Jenkins 배포 중단 시 복구·재시도](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/jenkins-deployment-recovery) · [개발 서버 운영 문서 모음](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/reference-notes) · [팀 인프라·배포 가이드](https://app.notion.com/p/4246da9ae26a8155865dc26bada91738)
