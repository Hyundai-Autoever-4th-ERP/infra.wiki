# Auth 로그인은 성공했는데 왜 부품 API는 요청을 거절할까?

직원이 로그인하면 인증 서비스(Auth)가 유효기간이 있는 **액세스 토큰**을 발급한다. 이후 부품 서비스(Item)에 요청할 때 이 토큰을 함께 보낸다. 서버는 요청한 직원이 누구인지(인증), 그 직원이 이 작업을 할 수 있는지(권한)를 차례로 확인한다.

예를 들어 지점 직원이 로그인한 뒤 부품 상세를 열면 200이지만, 같은 토큰으로 단가를 바꾸려 하면 403이 돌아온다. 이때 다시 로그인해도 결과는 같다. 반면 목록 조회부터 401이라면 부품 서비스가 그 토큰을 유효한 액세스 토큰으로 받아들였는지부터 봐야 한다. [부품 API 권한 설정](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/blob/main/src/main/java/erp/item/config/ItemSecurity.java)

## 로컬 토큰으로 확인하기 어려웠던 것

처음에는 Swagger 테스트용 토큰을 로컬 스크립트에서 따로 만들었다. 이 방식으로는 부품 API를 호출할 수 있어도 Auth가 실제로 발급하는 토큰과 부품의 검증 설정이 맞는지 확인하기 어려웠다. 그래서 스크립트를 걷어내고 Auth 로그인으로 받은 액세스 토큰을 Swagger에 넣는 흐름으로 바꿨다. [변경 커밋](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/commit/20dcd73aff23c2cf3aa819f96139b93ee8b74a3f)

외부 요청의 JWT 서명과 만료는 Gateway가 검사한다. Item은 요청을 보낸 쪽이 Gateway 또는 허용된 내부 서비스인지 확인하고, 전달된 ACCESS 토큰에서 사번·역할·만료 시각을 검사한다. 이 검사를 통과한 뒤 요청 종류와 직원 역할을 대조한다. 조회는 인증된 직원에게 열려 있고, 등록과 수정은 본사 직원·본사 관리자·관리자에게 허용된다. [토큰 검증 코드](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/blob/main/src/main/java/erp/item/config/TrustedBearerClaims.java) · [역할별 허용 범위](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/blob/main/src/main/java/erp/item/config/ItemSecurity.java)

## 같은 품번으로 요청했을 때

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
2. **부품 (Item)** 의 **Authorize**에 토큰 값만 입력한 뒤 `GET /api/v1/items`를 실행한다. HTTP 200이면 조회에 성공했다. `data.content`가 빈 배열이어도 정상이다.

401이 계속되면 요청 시각과 경로, 응답의 `X-ERP-Gateway-Slot`과 `X-ERP-Item-Slot`을 기록한다. 내부 Nginx 접근 로그에서 Item으로 전달됐는지 확인한 뒤, 해당 Item 슬롯 로그의 `Item authentication rejected`를 찾는다.

| Item 로그의 `reason` | 확인할 내용 |
| --- | --- |
| `untrusted_peer` | 접속 IP가 허용된 호출 경로와 일치하는지 본다. `lookupFailed=true`이면 허용 호스트 중 이름 조회에 실패한 항목이 있었다는 뜻이다. |
| `claim_parse` 또는 `token_type` | Bearer에 넣은 값이 Auth가 발급한 액세스 토큰인지 확인한다. |
| `missing_subject`, `missing_role`, `missing_expiration`, `expired` | 각각 사번·역할·만료 시각 누락 또는 유효기간 만료를 뜻한다. |

12월 10일 오후 지점 계정의 조회가 네 번 실패했지만 당시에는 거절 사유가 로그에 없었다. 진단 로그 배포 후 같은 지점 계정과 본사 계정으로 목록과 일괄 조회가 모두 성공했다. 당시 401의 원인은 확정되지 않았다. [진단 로그 변경](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/pull/25) · [개발 배포](https://cog-jenkins.duckdns.org/job/erp-item/job/main/18/)
