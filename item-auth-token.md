# Auth 로그인은 성공했는데 왜 부품 API는 요청을 거절할까?

지점 직원이 로그인한 뒤 부품 상세를 열면 200이지만, 같은 토큰으로 단가를 바꾸려 하면 403이 돌아온다. 이때 다시 로그인해도 결과는 같다. 반면 목록 조회부터 401이라면 부품 서비스가 그 토큰을 유효한 액세스 토큰으로 받아들였는지부터 봐야 한다. [부품 API 권한 설정](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/blob/1ddcb4dd8f64f47213404815a508626755aff697/src/main/java/erp/item/config/ItemSecurity.java)

## 로컬 토큰으로 확인하기 어려웠던 것

처음에는 Swagger 테스트용 토큰을 로컬 스크립트에서 따로 만들었다. 이 방식으로는 부품 API를 호출할 수 있어도 Auth가 실제로 발급하는 토큰과 부품의 검증 설정이 맞는지 확인하기 어려웠다. 그래서 스크립트를 걷어내고 Auth 로그인으로 받은 액세스 토큰을 Swagger에 넣는 흐름으로 바꿨다. [변경 커밋](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/commit/20dcd73aff23c2cf3aa819f96139b93ee8b74a3f)

부품 서비스는 Auth와 같은 방식으로 서명을 확인하고, 만료 시각과 사번이 있는 액세스 토큰만 받는다. 이 검사를 통과한 뒤 요청 종류와 직원 역할을 대조한다. 조회는 인증된 직원에게 열려 있고, 등록과 수정은 본사 직원·본사 관리자·관리자에게 허용된다. [토큰 검증 코드](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/blob/1ddcb4dd8f64f47213404815a508626755aff697/src/main/java/erp/item/config/AuthTokenConfig.java) · [역할별 허용 범위](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/blob/1ddcb4dd8f64f47213404815a508626755aff697/src/main/java/erp/item/config/ItemSecurity.java)

## 같은 품번으로 요청했을 때

| 요청 | 기대 결과 |
| --- | --- |
| 만료된 액세스 토큰으로 목록 조회 | 401 · 토큰 검증 실패 |
| 유효한 지점 직원 토큰으로 상세 조회 | 200 · 부품 상세 반환 |
| 같은 지점 직원 토큰으로 단가 수정 | 403 · 쓰기 권한 부족 |
| 유효한 본사 관리자 토큰으로 단가 수정 | 200 · 변경된 단가 반환 |

토큰 검증 테스트는 서명 설정에 맞는 액세스 토큰을 받아들이고, 리프레시 토큰이나 다른 키로 서명한 토큰은 거부하는지 확인한다. API 통합 테스트는 만료된 토큰의 조회와 지점 직원의 쓰기 요청이 각각 401과 403으로 구분되는지 확인한다. [토큰 검증 테스트](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/blob/1ddcb4dd8f64f47213404815a508626755aff697/src/test/java/erp/item/config/AuthTokenConfigTest.java) · [부품 API 통합 테스트](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/blob/1ddcb4dd8f64f47213404815a508626755aff697/src/test/java/erp/item/integration/ItemApiIntegrationTest.java)

**로그인에 성공해도 부품의 모든 기능이 열리는 것은 아니다.** 부품 API에서 401을 받으면 Swagger에 현재 로그인 응답의 액세스 토큰을 넣었는지 확인한다. 같은 토큰으로 조회에 성공하고 수정에서만 403을 받으면 그 계정에 부품 쓰기 권한이 있는지 확인한다.
