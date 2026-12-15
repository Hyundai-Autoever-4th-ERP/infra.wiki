# 계정을 정지했는데 왜 내 정보는 계속 보였을까?

> **수정 후 개발 서버에서는** 계정을 정지하자 부품과 내 정보 조회가 모두 403으로 거절됐다. [배포 후 검증 기록](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-blocklist-benchmark#개발-서버에서-정지부터-해제까지)에서 정지를 해제한 뒤의 결과도 볼 수 있다.

## 처음 발견한 증상

관리자가 직원을 정지시킨 뒤, 그 직원이 로그인할 때 받은 토큰으로 부품 목록을 다시 요청했다. 예상대로 403이 돌아왔다. 그런데 같은 토큰으로 내 정보를 조회하자 이름과 사번이 그대로 보였다. 응답에 적힌 계정 상태도 눈에 띄었다. **`SUSPENDED`였다.**

2026년 12월 15일, Redis에서 차단 여부를 확인하는 버전(V2)을 배포하기 전 로컬에서 확인한 결과다. Auth, Gateway, Item을 PostgreSQL과 Redis에 연결했다. 조회에는 처음 발급받은 직원 토큰을 계속 썼다. 정지와 해제는 별도 관리자 계정으로 진행했다.

## 수정 전 로컬에서 같은 토큰으로 두 API를 호출한 결과

| 확인 시점 | 부품 목록 `GET /api/v1/items?size=1` | 내 정보 `GET /api/users/me` |
| --- | --- | --- |
| 정지 전 | 200 | 200 · ACTIVE |
| 정지 직후 | 403 · ACCOUNT_SUSPENDED | 200 · SUSPENDED |
| Redis를 두고 Auth와 Gateway Green 재시작 후 | 403 · ACCOUNT_SUSPENDED | 200 · SUSPENDED |
| 정지 해제 후 | 200 | 200 · ACTIVE |

Gateway Blue와 Green의 결과가 같았다. 정지 직후 DB에는 `SUSPENDED`가 저장됐고 Redis에는 `blocked:{사번}` 키가 생겼다. 다시 로그인하면 403, 정지 전에 받은 리프레시 토큰으로 재발급을 요청하면 401이었다. 정지를 해제해도 이미 폐기한 리프레시 토큰은 다시 쓸 수 없었다.

## 내 정보 응답에는 왜 정지 상태가 보였을까?

[수정 전 Gateway 경로 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/35364d0fdd5d0f8d317c6fe9ef8188d1738da54f/api-gateway/src/main/resources/application.yml#L36-L59)을 보면 부품 요청은 `AccessToken` 필터를 거친다. 필터가 토큰의 사번으로 Redis를 조회해 차단 키를 찾았으니 Item까지 갈 필요가 없었다.

`/api/users/me`는 로그인과 같은 라우트에 묶여 이 필터를 건너뛰었다. [Auth의 인증 필터](https://github.com/Hyundai-Autoever-4th-ERP/erp-auth/blob/879bfd21ad869dd006ce35cdf1a2cff4f9b6d195/src/main/java/erp/auth/global/security/JwtAuthenticationFilter.java#L42-L50)는 **토큰을 발급할 당시**의 상태를 읽는다. 로그인할 때 이 직원은 `ACTIVE`였다. 인증을 통과한 뒤 [내 정보 조회 코드](https://github.com/Hyundai-Autoever-4th-ERP/erp-auth/blob/879bfd21ad869dd006ce35cdf1a2cff4f9b6d195/src/main/java/erp/auth/user/service/UserService.java#L196-L203)가 DB에서 **현재** 상태를 읽었다. 그래서 요청은 성공했는데 응답에는 정지된 직원이 보였다.

## 경로를 분리한 뒤

[Gateway #56](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/56)에서 로그인과 토큰 재발급 POST 요청을 공개 경로로 분리하고 사용자 API와 로그아웃에 액세스 토큰 필터를 적용했다. [#54](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/54)의 Redis 조회까지 연결한 뒤 같은 절차를 반복했다.

로컬에서 정지 직후 Blue와 Green 모두 부품과 내 정보 조회에 403을 반환했다. Green을 재시작해도 차단이 유지됐다. 정지를 해제하니 두 요청 모두 200으로 돌아왔고, 폐기한 리프레시 토큰은 계속 401이었다. [V1과 V2의 차단 시간 및 부하 비교](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-blocklist-benchmark)에 측정 조건과 결과를 정리했다.

이 검사는 Gateway를 통과하는 외부 요청에 적용된다. 서비스에 직접 보낸 요청은 Gateway 필터를 거치지 않는다.

최초 재현에 사용한 코드 · [Auth 879bfd2](https://github.com/Hyundai-Autoever-4th-ERP/erp-auth/blob/879bfd21ad869dd006ce35cdf1a2cff4f9b6d195/src/main/java/erp/auth/user/service/UserService.java#L171-L203) · [Gateway 35364d0](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/35364d0fdd5d0f8d317c6fe9ef8188d1738da54f/api-gateway/src/main/java/erp/gateway/AccessTokenGatewayFilterFactory.java#L50-L76) · [Item 62b5002](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/commit/62b5002aca49c30437923ea2e9df4cea761f3dde)

[다음 글 · Gateway가 정상으로 표시되는데 부품 조회는 왜 503일까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-health)
