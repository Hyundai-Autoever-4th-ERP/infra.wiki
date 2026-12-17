# 개발 서버 운영 문서 모음

개발 API와 Grafana는 같은 AWS 가상 서버(EC2)에서 실행하고 Jenkins는 별도 서버에서 실행한다. **빌드가 멈춰도 이미 배포된 ERP는 계속 동작할 수 있다.** 문제가 생긴 화면과 마지막으로 성공한 작업을 먼저 확인한다.

## 팀원이 먼저 확인할 것

| 증상 | 첫 확인 | 자세한 절차 |
| --- | --- | --- |
| API가 느리거나 오류가 늘었다 | [Grafana](https://cog-monitor.duckdns.org/d/erp-dev)에서 발생 시각을 맞추고 Gateway 지표 수집, Redis 조회, 서비스 상태를 차례로 본다. | [대시보드 읽는 법과 경보 기준](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/grafana-prometheus) |
| 주문이 승인됐는데 알림이 오지 않는다 | 판매 Outbox에서 주문번호와 이벤트 유형(`SO_APPROVED`)으로 승인 기록을 찾는다. `SENT`라면 이벤트 ID와 수신자 사번으로 알림함을 확인한다. | [판매 전송 상태](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/grafana-prometheus#예시-3-주문은-승인됐는데-알림이-오지-않는다) · [재시도와 중복 판정](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/notification-retry) |
| 공유 DB에서 데이터가 사라진 것 같다 | 담당자와 해당 데이터의 추가 변경을 멈추고 마지막 정상 시각과 영향받은 테이블을 기록한다. | [백업 확인과 복구 순서](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/dev-operations#손실이-의심될-때) |
| 브라우저에 인증서 경고가 뜬다 | 개발 API·Grafana·Jenkins 중 어느 주소에서 경고가 뜨는지 보고 인증서의 도메인과 만료일을 확인한다. | [서버별 인증서 점검](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/certificate-renewal) |
| Swagger는 열리는데 부품 조회가 거절된다 | 로그인 후 부품 목록을 조회하고 응답의 상태 숫자와 오류 코드를 함께 본다. | [401·403 구분](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-auth-token) · [503 원인 확인](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-health) |
| 빌드가 대기 중이다 | Jenkins에서 빌드 노드가 오프라인인지, 디스크 경고가 있는지 확인한다. | [디스크 사용량과 자동 정리](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/jenkins-disk) |
| 빌드할 때 같은 파일을 또 받는다 | 두 빌드의 브랜치와 다운로드 기록을 비교한다. | [Gradle 캐시](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gradle-cache) |
| 배포 중 Jenkins가 멈췄다 | 새 배포를 시작하기 전에 해당 빌드의 `Console Output`에서 마지막 명령의 결과를 찾는다. | [배포 중단 시 복구 순서](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/jenkins-deployment-recovery) |
| 배포가 끝났는데 어느 버전이 응답하는지 모르겠다 | 응답에 표시된 서비스별 슬롯과 Jenkins가 전환한 슬롯을 비교한다. | [전환과 복원 판정](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback) |

## 인프라 담당자에게 확인을 요청할 때

- **API 문제** — 발생 시각(한국 시각), 요청 경로와 방식, 응답 상태와 오류 코드, 확인한 슬롯과 응답 헤더의 `X-Request-Id`를 전달한다. 비밀번호와 토큰, 쿠키는 제외한다.
- **배포 문제** — 서비스 이름, 빌드 링크와 번호, 배포 커밋, 실행 시각을 전달한다. 명령 ID가 보이면 함께 전달한다.

담당자는 Jenkins에서 배포 결과를 확인할 수 없을 때 AWS Systems Manager(SSM)의 실행 기록을 대조한다. 기존 명령이 끝났는지 확인한 뒤에 [복구와 재배포 중 무엇이 필요한지](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/jenkins-deployment-recovery) 판단한다.

[위키 홈](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki) · [통합 Swagger](https://cog-erp.duckdns.org/swagger-ui/index.html) · [Jenkins](https://cog-jenkins.duckdns.org/) · [Grafana](https://cog-monitor.duckdns.org/d/erp-dev) · [팀 인프라·배포 가이드](https://app.notion.com/p/4246da9ae26a8155865dc26bada91738)
