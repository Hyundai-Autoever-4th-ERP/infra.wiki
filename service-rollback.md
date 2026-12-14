# 개발 서버 배포 판정과 복구

배포가 중단됐다면 [Jenkins 배포 중단 시 복구·재시도](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/jenkins-deployment-recovery)에서 마지막 콘솔 메시지에 맞는 조치를 확인한다.

팀원이 쓰는 API 주소는 배포 중에도 같다. 예를 들어 부품 서비스의 Blue가 요청을 받는 동안 Green에 새 버전을 띄워 시험한다. 이때 Blue가 **활성 슬롯**, Green이 **후보 슬롯**이다. 다음 배포에서는 두 색의 역할이 바뀔 수 있다.

Gateway와 여섯 업무 서비스는 각각 이 방식으로 배포한다. 한 번에 한 서비스의 후보를 띄우고, 직접 호출이 성공하면 요청을 전달하는 Nginx가 새 요청을 후보 슬롯으로 보낸다. 공개 HTTPS 경로에서도 슬롯과 응답을 확인한 뒤 기존 연결 처리가 끝나면 이전 슬롯을 중지한다. Gateway는 Jenkins의 Swagger 실행까지 통과해야 배포가 확정된다. [슬롯 전환 코드](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/deploy/blue-green.py)

## 개발 환경에서 블루·그린을 쓰는 이유

팀 연동·시연 중에는 요청이 특정 시간과 기능에 몰린다. 예를 들어 새 버전에 트래픽의 5%를 보내도 그 시간에 주문 생성 요청이 한 건도 없을 수 있다. 현재 방식은 후보 슬롯에 정해진 API를 직접 호출하므로 트래픽을 기다리지 않고 전환 여부를 판단할 수 있다.

새 버전에 일부 요청만 먼저 보내는 방식을 **카나리 배포**라고 한다. 이 방식을 검토할 시점은 일부 사용자에게 먼저 기능을 제공하고, 두 버전의 실제 업무 성공률과 응답 시간을 비교할 필요가 생길 때다. 그때는 어느 요청을 후보로 보낼지, 몇 건을 관측한 뒤 확대할지, 어떤 오류에서 중단할지를 함께 정한다.

## 배포가 멈췄을 때

| Jenkins에서 마지막으로 확인한 단계 | 확인할 내용과 조치 |
| --- | --- |
| 후보 기동 전 메모리 검사 | 로그의 가용 메모리와 해당 서비스의 최소 요구량을 비교한다. 이 단계에서 멈추면 기존 슬롯이 계속 요청을 받는다. |
| 후보의 헬스·API 검사 또는 전환 직후 공개 경로 검사 실패 | 콘솔에서 처음 실패한 요청을 찾는다. 로그에서 이전 슬롯 복구가 끝났는지 확인하고 공개 주소에서 같은 API를 다시 호출한다. |
| Gateway 전환 후 Swagger 검사 중 Jenkins 중단 | `erp-dev-release`에서 `api-gateway`와 `RECHECK_GATEWAY`를 선택한다. Jenkins가 전환 기록을 읽고 검증을 이어가거나 이전 슬롯을 복구한다. |
| 업무 서비스 전환 중단 또는 기존 연결 종료 대기 | AWS Systems Manager(SSM)의 배포 작업 문서 `ERP-DeployServiceDev`에서 해당 서비스와 `operation=pending`으로 재개한다. 확정 단계(`accepting`)면 새 슬롯의 검증과 정리를 마치고, 그 전 단계면 이전 슬롯을 복구한다. |

어느 슬롯이 응답하는지는 공개 주소에서 확인할 수 있다. 아래 요청은 부품 OpenAPI 문서의 HTTP 상태와 Gateway·Item 슬롯 헤더를 보여 준다. 직원 권한까지 확인하려면 Swagger에서 로그인한 뒤 같은 릴리스의 부품 목록도 조회한다.

```sh
curl -fsS -D - -o /dev/null https://cog-erp.duckdns.org/docs/item | grep -Ei '^(HTTP/|X-ERP-(Gateway|Item)-Slot:)'
```

두 슬롯은 같은 서비스 DB를 사용한다. 슬롯을 되돌려도 이미 반영된 SQL과 업무 데이터는 남으므로, 스키마를 변경하는 릴리스는 이전 버전과의 호환성을 배포 전에 확인한다.

## 2026-12-10 개발 서버 검증 기록

| 대상 | 확인한 범위 |
| --- | --- |
| Gateway 및 서비스 간 통신 | 슬롯 전환 중 공개 경로 193회, Item 내부 조회 184회에서 실패 0건. Sales에서 Item 고정 주소로 직접 조회하는 경로도 확인했다. |
| Auth · Item · Inventory · Procurement · Notification | Auth 로그인, 부품 목록, 창고 목록, 공급사 목록, 직원 알림함을 실제 호출했다. 부품과 알림은 HTTP 200이고 `data.content`가 배열이면 빈 목록도 정상이다. |
| Sales | 당시 배포된 `main`(`2fc9d16`)은 헬스와 Swagger 문서가 응답했으나 명세의 `paths`가 비어 있었다. 이후 주문 API가 배포됐고, 아래 표에 실제 주문 생성과 상세 조회 결과를 기록했다. |

[인프라 변경 PR #23](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/23) · [개발 배포 빌드 #24](https://cog-jenkins.duckdns.org/job/erp-dev-release/24/) · [서비스별 API 검사 코드](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/deploy/check-dev-api.sh)

도메인 전환 후 Gateway와 Swagger 실행을 확인했다. [도메인 전환 빌드 #25](https://cog-jenkins.duckdns.org/job/erp-dev-release/25/) · [후속 검증 빌드 #26](https://cog-jenkins.duckdns.org/job/erp-dev-release/26/)

### Sales 개발 DB와 주문 API

| 12월 10일 검증 대상 | 결과 |
| --- | --- |
| 개발 RDS의 `sales_db` | 기존 주문 테이블에 `branch_code`가 없어 #8의 인덱스 생성이 실패했다. 테이블 구조를 복사한 PostgreSQL 17에서 변경 SQL과 주문·품목 저장을 검증한 뒤 개발 DB에 반영했다. 반영 전후 주문·품목은 각각 0건이었다. |
| [Sales #8의 `cc73ecd`](https://github.com/Hyundai-Autoever-4th-ERP/erp-sales/pull/8) | 해당 커밋을 개발 DB에 연결해 별도로 기동했다. 헬스 체크는 `UP`, OpenAPI에는 주문 생성·목록·요약 경로가 표시됐다. 검증 인스턴스는 확인 후 종료했다. |
| 공개 Gateway · 16:53 KST | 당시 [Sales 명세](https://cog-erp.duckdns.org/docs/sales)의 `paths`는 비어 있었다. |
| 개발 서버 · 22:53 KST | 지점 계정으로 품번 두 개를 담아 판매 요청서를 작성했다. 같은 초에 내부 Nginx에서 Sales → Item 일괄 조회 **200**, 요청서 생성 **201**, 생성한 요청서의 상세 조회 **200**을 확인했다. |

## Jenkins 배포 실패 로그 읽기

실패한 빌드의 **Console Output**에서 마지막 종료 코드 위로 올라가 처음 실패한 서비스와 요청을 찾는다. 아래 문구는 개발 서버의 [API 검사 스크립트](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/deploy/check-dev-api.sh)가 출력한다.

| 로그 문구 또는 증상 | 확인할 내용 |
| --- | --- |
| `configure a documented smoke request before deployment` | 검사 스크립트의 경로와 HTTP 메서드를 배포된 OpenAPI 명세와 비교한다. Auth 로그인은 POST, 업무 목록 조회는 GET이다. |
| `auth: login returned 401` | 로그인 단계에서 실패했다. 검증 계정의 사번·비밀번호와 계정 상태를 확인한다. |
| 목록 GET이 401 또는 403 | 401이면 호출에 사용한 액세스 토큰과 거절한 서비스를 확인한다. Item까지 도달했다면 같은 시각의 [Item 인증 로그](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-auth-token)를 본다. 403이면 계정 역할에 해당 API 권한이 있는지 확인한다. |
| `expected a list at data.content` | HTTP 200을 받았지만 목록 형식이 다르다. Item·Notification·Sales는 `data.content`가 배열이어야 한다. 빈 배열도 통과한다. Inventory의 창고 목록은 `data` 자체가 배열이다. |
| `empty OpenAPI document; business API unverified` | Sales 명세에 API 경로가 없어 업무 호출을 건너뛰었다. 빌드가 성공해도 주문 API가 검증된 것은 아니므로 [Sales 명세](https://cog-erp.duckdns.org/docs/sales)와 배포 커밋을 확인한다. |

[위키 홈](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki) · [알림 중복 접수](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/notification-retry)
