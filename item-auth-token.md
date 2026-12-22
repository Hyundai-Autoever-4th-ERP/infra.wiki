# Auth 로그인은 성공했는데 왜 부품 API는 요청을 거절할까?

직원이 로그인하면 인증 서비스(Auth)가 유효기간이 있는 **액세스 토큰**을 발급한다. 이후 부품 서비스(Item)에 요청할 때 이 토큰을 함께 보낸다. 서버는 요청한 직원이 누구인지(인증), 그 직원이 이 작업을 할 수 있는지(권한)를 차례로 확인한다.

예를 들어 지점 직원은 부품 상세를 볼 수 있지만 단가를 바꿀 수는 없다. 이때는 다시 로그인해도 수정 권한이 생기지 않는다. [부품 API 권한 설정](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/blob/main/src/main/java/erp/item/config/ItemSecurity.java)

## 같은 요청이 거절돼도 확인할 곳이 다르다

| 화면에 나타난 결과 | 먼저 확인할 것 |
| --- | --- |
| 목록 조회부터 401 | 로그인할 때 받은 액세스 토큰이 요청에 들어갔는지, 만료됐는지 확인한다. |
| 조회도 403이고 `ACCOUNT_SUSPENDED`가 보임 | [Gateway가 계정 정지를 확인했다](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-suspended-account). 관리자가 계정 상태를 확인한다. |
| 조회는 200이고 단가 수정만 403 | 해당 직원의 역할에 수정 권한이 있는지 확인한다. |
| 503과 `AUTH_UNAVAILABLE`이 보임 | [Gateway가 Redis에서 정지 여부를 확인할 수 있는지](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-health) 점검한다. |

## 로컬 토큰으로 확인하기 어려웠던 것

처음에는 Swagger 테스트용 토큰을 로컬 스크립트에서 따로 만들었다. 이 방식으로는 부품 API를 호출할 수 있어도 Auth가 실제로 발급하는 토큰과 부품의 검증 설정이 맞는지 확인하기 어려웠다. 그래서 스크립트를 걷어내고 Auth 로그인으로 받은 액세스 토큰을 Swagger에 넣는 흐름으로 바꿨다. [변경 커밋](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/commit/20dcd73aff23c2cf3aa819f96139b93ee8b74a3f)

외부 요청에서는 Gateway가 액세스 토큰(JWT)의 서명과 만료 시각을 검사한다. 유효한 토큰이면 Redis에서 사번별 차단 여부를 확인한다. Item은 요청을 보낸 쪽이 Gateway 또는 허용된 내부 서비스인지 확인하고, 전달된 ACCESS 토큰에서 사번·역할·만료 시각을 검사한다. 이 검사를 통과한 뒤 요청 종류와 직원 역할을 대조한다. 조회는 인증된 직원에게 열려 있고, 등록과 수정은 본사 직원·본사 관리자·관리자에게 허용된다. [토큰 검증 코드](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/blob/main/src/main/java/erp/item/config/TrustedBearerClaims.java) · [역할별 허용 범위](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/blob/main/src/main/java/erp/item/config/ItemSecurity.java)

## 계정이 정상일 때 같은 품번으로 확인한 권한 차이

| 요청 | 기대 결과 |
| --- | --- |
| 만료된 액세스 토큰으로 목록 조회 | 401 · 토큰 검증 실패 |
| 유효한 지점 직원 토큰으로 상세 조회 | 200 · 부품 상세 반환 |
| 같은 지점 직원 토큰으로 단가 수정 | 403 · 쓰기 권한 부족 |
| 유효한 본사 관리자 토큰으로 단가 수정 | 200 · 변경된 단가 반환 |

Item 테스트는 허용된 내부 서비스의 직접 호출과 신뢰할 수 없는 주소에서 들어오는 요청을 구분하는지 확인한다. API 통합 테스트는 만료된 토큰의 조회와 지점 직원의 쓰기 요청이 각각 401과 403으로 구분되는지 확인한다. [토큰 검증 테스트](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/blob/main/src/test/java/erp/item/config/TrustedBearerClaimsTest.java) · [부품 API 통합 테스트](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/blob/main/src/test/java/erp/item/integration/ItemApiIntegrationTest.java)

## 개발 서버에서 401이 다시 발생하면

[통합 Swagger](https://cog-erp.duckdns.org/swagger-ui/index.html)에서 로그인부터 다시 확인할 수 있다.

1. **사용자·인증 (User/Auth)** 에서 `POST /api/auth/login`을 실행하고 응답의 `data.accessToken`을 복사한다.
2. **부품 (Item)** 의 **Authorize**에 토큰 값만 입력한 뒤 `GET /api/items`를 실행한다. HTTP 200이면 조회에 성공했다. `data.content`가 빈 배열이어도 정상이다.

401이 계속되면 요청 시각과 경로, 응답의 `X-Request-Id`, `X-ERP-Gateway-Slot`과 `X-ERP-Item-Slot`을 기록한다. **로그를 공유할 때 토큰과 쿠키는 제외한다.**

### 운영자가 로그에서 거절 지점 찾기

[Grafana 로그 화면](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/logs/README.md)에서 요청 ID로 검색할 수 있는 대상은 Gateway다. 여기서 요청 경로와 응답 상태를 확인한다. 업무 서비스의 수집 로그에는 시각, 슬롯, 로그 수준, 예외 유형 등만 남는다.

Item까지 요청이 전달됐다면 응답 헤더에 표시된 Item 슬롯의 원본 로그에서 `Item authentication rejected`를 찾는다. `reason`이 거절 단계를 알려 준다. 시각과 슬롯만 일치하면 같은 요청인지 확정할 수 없다.

| Item 로그의 `reason` | 확인할 내용 |
| --- | --- |
| `untrusted_peer` | 접속 IP가 허용된 호출 경로와 일치하는지 본다. `lookupFailed=true`이면 허용 호스트 중 이름 조회에 실패한 항목이 있었다는 뜻이다. |
| `claim_parse` 또는 `token_type` | Bearer에 넣은 값이 Auth가 발급한 액세스 토큰인지 확인한다. |
| `missing_subject`, `missing_role`, `missing_expiration`, `expired` | 각각 사번·역할·만료 시각 누락 또는 유효기간 만료를 뜻한다. |

12월 10일 오후 지점 계정의 조회가 네 번 실패했지만 당시에는 거절 사유가 로그에 없었다. 진단 로그 배포 후 같은 지점 계정과 본사 계정으로 목록과 일괄 조회가 모두 성공했다. 당시 401의 원인은 확정되지 않았다. [진단 로그 변경](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/pull/25) · [개발 배포](https://cog-jenkins.duckdns.org/job/erp-item/job/main/18/)
