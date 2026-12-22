# 새 슬롯으로 언제 전환하고, 언제 되돌릴까?

부품 서비스를 배포하는 동안에도 직원은 `GET /api/items`로 부품 목록을 조회한다. 기존 버전이 이 요청을 처리하는 동안 새 버전은 어디서 시험할까?

개발 서버에는 부품 서비스를 실행할 자리가 두 개 있다. 이 자리를 **슬롯**이라고 부른다. 지금 요청을 받는 Blue를 **활성 슬롯**, 새 버전을 시험하는 Green을 **후보 슬롯**이라고 하자. 다음 배포에서는 두 색의 역할이 바뀔 수 있다.

> 지금 배포가 멈췄다면 [Jenkins에서 기존 배포 명령을 확인하고 복구하는 순서](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/jenkins-deployment-recovery)를 따른다. Jenkins가 결과를 기다리다 멈춘 뒤에도 개발 서버는 전환 작업을 계속할 수 있다.

## 부품 목록 요청은 어느 쪽으로 갈까?

어느 슬롯으로 요청을 보낼지는 Nginx가 정한다. 새 버전이 첫 검사를 통과하면 Nginx가 새 요청을 Green으로 보낸다. 그다음에는 **직원이 쓰는 주소로도 새 버전이 잘 응답하는지** 확인한다.

| 배포 단계 | 새 요청을 받는 곳 | 확인하는 내용 |
| --- | --- | --- |
| 배포 전 | Blue | 두 버전을 함께 띄울 만큼 메모리가 남았는지, 기존 서비스가 정상인지 확인한다. 가용 메모리가 로그의 최소 요구량보다 작으면 여기서 멈춘다. |
| 후보 검사 | Blue | Green이 실행 준비를 마쳤는지 확인한 뒤 Green에 직접 부품 목록을 요청한다. 실패하면 Blue가 계속 요청을 받는다. |
| 전환 직후 | Green | 공개 주소로 부품 API 문서를 요청해 HTTP 200과 Green을 가리키는 응답 헤더를 확인한다. 부품 목록 조회와 Sales에서 Item을 호출하는 경로도 검사한다. |
| 전환 후 DNS 조회 실패로 검사 보류 | Green 유지 | 두 슬롯을 남겨 둔다. [주소 조회가 복구되면 공개 경로를 다시 검사한다](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/jenkins-deployment-recovery#dns-조회가-실패하면). |
| 전환 직후 응답 또는 슬롯 검사 실패 | Blue로 복원 | Nginx가 다시 Blue로 요청을 보내도록 바꾸고, 공개 주소에서 Blue의 응답을 재검사한다. |
| 검사 통과 후 배포 확정 | Green | 기존 연결에서 처리하던 요청이 끝나면 배포한 이미지를 기록하고 Blue를 중지한다. |

Gateway와 여섯 업무 서비스가 각각 두 슬롯을 사용한다. 개발 서버에서는 한 번에 한 서비스만 전환한다.

Gateway 전환 후 Jenkins는 Vercel 고정 주소와 개발 미리보기 주소의 로그인 사전 요청을 허용하고 미등록 주소를 차단하는지 확인한다. 통과하면 브라우저에서 통합 Swagger를 열고 공급사(`/api/vendors`), 구매 발주(`/api/purchase-orders`), 판매 주문(`/api/sales-orders`), 부품(`/api/items`), 알림(`/api/notifications`) 목록을 조회한다.

DNS 조회가 계속 실패하면 Jenkins는 검증을 보류한다. 다른 이유로 브라우저 검사가 실패하면 기존 경로의 목록과 Swagger 문서에 직접 접근해 응답을 확인한다. 직접 확인은 통과하는데 브라우저 검사가 두 번 실패하면 종료 코드 `42`를 반환한다. 이때 Jenkins는 이전 슬롯으로 되돌린 뒤 다시 검사한다. 다른 오류로 이 단계가 실패하면 빌드는 실패하지만 [Jenkins](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/Jenkinsfile.dev#L75-L85)는 이 단계에서 자동 복구를 요청하지 않는다.

[슬롯 전환 코드](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/deploy/blue-green.py) · [Swagger 실행 검사](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/ci/gateway/check-swagger.cjs)

**슬롯을 되돌려도 SQL로 바꾼 테이블 구조와 저장한 업무 데이터는 그대로 남는다.** 두 슬롯이 같은 서비스 DB를 쓰기 때문이다. 테이블 구조를 바꿀 때는 이전 버전도 그 구조에서 동작하는지 배포 전에 확인한다.

## 어느 슬롯이 응답하는지 확인하기

터미널에서 다음 명령을 실행하면 부품 API 문서의 HTTP 상태와 Gateway·Item 슬롯 헤더가 보인다.

```sh
curl -fsS -D - -o /dev/null https://cog-erp.duckdns.org/docs/item | grep -Ei '^(HTTP/|X-ERP-(Gateway|Item)-Slot:)'
```

예를 들어 `X-ERP-Gateway-Slot: blue`와 `X-ERP-Item-Slot: green`이 함께 보이면 요청이 Gateway의 Blue를 거쳐 부품 서비스의 Green으로 갔다. 두 색은 서로 달라도 된다. 부품 서비스를 배포했다면 **`X-ERP-Item-Slot`의 값**이 Jenkins 로그에서 예상한 슬롯과 같은지 확인한다.

문서가 열린다는 사실만으로는 직원 계정으로 부품을 조회할 수 있는지 알 수 없다. [통합 Swagger](https://cog-erp.duckdns.org/swagger-ui/index.html)에서 로그인한 뒤 같은 버전의 `GET /api/items`도 실행한다.

## 개발 환경에서 블루·그린을 쓰는 이유

연동 테스트나 시연을 할 때는 요청이 특정 시간과 기능에 몰린다. 새 버전에 전체 요청의 5%를 보내도 그동안 주문 생성 요청은 한 건도 없을 수 있다. 블루·그린 배포에서는 후보 슬롯에 정해진 API를 직접 호출하므로 팀원이 서비스를 사용할 때까지 기다릴 필요가 없다.

새 버전에 일부 요청만 먼저 보내는 방식을 **카나리 배포**라고 한다. 일부 사용자에게 먼저 기능을 제공하고 두 버전의 실제 업무 성공률과 응답 시간을 비교할 필요가 생기면 이 방식도 검토할 수 있다. 그때는 어떤 요청을 보낼지, 몇 건을 관찰한 뒤 대상을 늘릴지, 어떤 오류에서 중단할지 함께 정한다.

## Jenkins 배포 실패 로그 읽기

실패한 빌드의 **Console Output**에서 처음 실패한 서비스와 요청을 찾는다. 이전 슬롯으로 복원했다면 그 요청이 공개 주소에서 다시 성공하는지 확인한다. [서비스별 API 검사 코드](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/deploy/check-dev-api.sh)

| 로그 문구 또는 증상 | 확인할 내용 |
| --- | --- |
| `configure a documented smoke request before deployment` | 검사 스크립트의 경로와 HTTP 메서드를 배포된 OpenAPI 명세와 비교한다. Auth 로그인은 POST, 업무 목록 조회는 GET이다. |
| `auth: login returned 401` | 로그인 단계에서 실패했다. 검증 계정의 사번·비밀번호와 계정 상태를 확인한다. |
| 목록 GET이 401 또는 403 | 401이면 호출에 사용한 액세스 토큰과 거절한 서비스를 확인한다. Item까지 도달했다면 같은 시각의 [Item 인증 로그](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-auth-token)를 본다. 403이면 응답의 오류 코드를 먼저 본다. `ACCOUNT_SUSPENDED`는 계정 정지, `PASSWORD_CHANGE_REQUIRED`는 비밀번호 변경이 필요한 상태다. 권한 오류라면 계정 역할을 확인한다. |
| `expected a list at data.content` | HTTP 200을 받았지만 목록 형식이 다르다. Item·Notification·Sales는 `data.content`가 배열이어야 한다. 빈 배열도 통과한다. Inventory의 창고 목록은 `data` 자체가 배열이다. |
| `empty OpenAPI document; business API unverified` | Sales 명세에 API 경로가 없어 업무 호출을 건너뛰었다. 빌드가 성공했어도 [Sales 명세](https://cog-erp.duckdns.org/docs/sales)와 배포 커밋을 보고 주문 API를 따로 확인한다. |

## 2026-12-10 개발 서버 검증 기록

| 대상 | 확인한 범위 |
| --- | --- |
| Gateway 및 서비스 간 통신 | 슬롯 전환 중 공개 경로 193회, Item 내부 조회 184회에서 실패가 한 건도 없었다. Sales에서 Item 고정 주소로 직접 조회하는 경로도 확인했다. |
| Auth · Item · Inventory · Procurement · Notification | Auth 로그인, 부품 목록, 창고 목록, 공급사 목록, 직원 알림함을 실제 호출했다. 부품과 알림은 HTTP 200이고 `data.content`가 배열이면 빈 목록도 정상이다. |
| Sales | 당시 배포된 `main`(`2fc9d16`)은 상태 검사와 Swagger 문서 요청에 응답했지만 명세의 `paths`가 비어 있었다. 이후 주문 API를 배포하고 실제 주문 생성과 상세 조회를 확인했다. |

[인프라 변경 PR #23](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/23) · [개발 배포 빌드 #24](https://cog-jenkins.duckdns.org/job/erp-dev-release/24/) · [서비스별 API 검사 코드](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/deploy/check-dev-api.sh)

도메인 전환 후 Gateway와 Swagger 실행을 확인했다. [도메인 전환 빌드 #25](https://cog-jenkins.duckdns.org/job/erp-dev-release/25/) · [후속 검증 빌드 #26](https://cog-jenkins.duckdns.org/job/erp-dev-release/26/)

### Sales 개발 DB와 주문 API

| 12월 10일 검증 대상 | 결과 |
| --- | --- |
| 개발 RDS의 `sales_db` | 기존 주문 테이블에 `branch_code`가 없어 #8의 인덱스 생성이 실패했다. 테이블 구조를 복사한 PostgreSQL 17에서 변경 SQL과 주문·품목 저장을 검증한 뒤 개발 DB에 반영했다. 반영 전후 주문·품목은 각각 0건이었다. |
| [Sales #8의 `cc73ecd`](https://github.com/Hyundai-Autoever-4th-ERP/erp-sales/pull/8) | 해당 커밋을 개발 DB에 연결해 별도로 기동했다. 헬스 체크는 `UP`, OpenAPI에는 주문 생성·목록·요약 경로가 표시됐다. 검증 인스턴스는 확인 후 종료했다. |
| 공개 Gateway · 16:53 KST | 당시 [Sales 명세](https://cog-erp.duckdns.org/docs/sales)의 `paths`는 비어 있었다. |
| 개발 서버 · 22:53 KST | 지점 계정으로 품번 두 개를 담아 판매 요청서를 작성했다. 같은 초에 내부 Nginx에서 Sales → Item 일괄 조회 **200**, 요청서 생성 **201**, 생성한 요청서의 상세 조회 **200**을 확인했다. |

[위키 홈](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki) · [알림 중복 접수](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/notification-retry)
