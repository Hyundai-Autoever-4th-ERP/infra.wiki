# 계정을 정지했는데 왜 내 정보는 계속 조회될까?

관리자가 직원을 정지시킨 뒤, 그 직원이 로그인할 때 받은 토큰으로 부품 목록을 다시 요청했다. 예상대로 403이 돌아왔다. 그런데 같은 토큰으로 내 정보를 조회하자 이름과 사번이 그대로 보였다. 응답에 적힌 계정 상태도 눈에 띄었다. **`SUSPENDED`였다.**

2026년 12월 15일, Redis에서 차단 여부를 확인하는 버전(V2)을 배포하기 전 로컬에서 확인한 결과다. Auth, Gateway, Item을 PostgreSQL과 Redis에 연결했다. 조회에는 처음 발급받은 직원 토큰을 계속 썼다. 정지와 해제는 별도 관리자 계정으로 진행했다.

## 같은 토큰으로 두 API를 번갈아 호출했다

| 확인 시점 | 부품 목록 `GET /api/v1/items?size=1` | 내 정보 `GET /api/users/me` |
| --- | --- | --- |
| 정지 전 | 200 | 200 · ACTIVE |
| 정지 직후 | 403 · ACCOUNT_SUSPENDED | 200 · SUSPENDED |
| Redis를 두고 Auth와 Gateway Green 재시작 후 | 403 · ACCOUNT_SUSPENDED | 200 · SUSPENDED |
| 정지 해제 후 | 200 | 200 · ACTIVE |

Gateway Blue와 Green의 결과가 같았다. 정지 직후 DB에는 `SUSPENDED`가 저장됐고 Redis에는 `blocked:{사번}` 키가 생겼다. 다시 로그인하면 403, 정지 전에 받은 리프레시 토큰으로 재발급을 요청하면 401이었다. 정지를 해제해도 이미 폐기한 리프레시 토큰은 다시 쓸 수 없었다.

## 내 정보 응답에는 왜 정지 상태가 보였을까?

[Gateway 경로 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/35364d0fdd5d0f8d317c6fe9ef8188d1738da54f/api-gateway/src/main/resources/application.yml#L36-L59)을 보면 부품 요청은 `AccessToken` 필터를 거친다. 필터가 토큰의 사번으로 Redis를 조회해 차단 키를 찾았으니 Item까지 갈 필요가 없었다.

`/api/users/me`는 로그인과 같은 라우트에 묶여 이 필터를 건너뛰었다. [Auth의 인증 필터](https://github.com/Hyundai-Autoever-4th-ERP/erp-auth/blob/879bfd21ad869dd006ce35cdf1a2cff4f9b6d195/src/main/java/erp/auth/global/security/JwtAuthenticationFilter.java#L42-L50)는 **토큰을 발급할 당시**의 상태를 읽는다. 로그인할 때 이 직원은 `ACTIVE`였다. 인증을 통과한 뒤 [내 정보 조회 코드](https://github.com/Hyundai-Autoever-4th-ERP/erp-auth/blob/879bfd21ad869dd006ce35cdf1a2cff4f9b6d195/src/main/java/erp/auth/user/service/UserService.java#L196-L203)가 DB에서 **현재** 상태를 읽었다. 그래서 요청은 성공했는데 응답에는 정지된 직원이 보였다.

## 수정 후 다시 확인할 것

[Gateway 리뷰에서](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/54#discussion_r4924417756) 로그인과 토큰 재발급은 액세스 토큰 없이 Auth로 보내고, 사용자 API와 로그아웃에는 차단 검사를 적용하자고 제안했다. 수정 후에는 아래 세 가지를 한 번에 확인해야 한다.

1. 로그인으로 받은 토큰을 보관하고 계정을 정지한다. Blue와 Green 양쪽에서 부품과 내 정보가 모두 403을 반환해야 한다.
2. 정지 상태에서 슬롯을 재시작해도 같은 결과가 나와야 한다. 해제 후에는 아직 만료되지 않은 액세스 토큰으로 두 요청이 성공해야 한다.
3. 로그인과 재발급 요청이 Gateway에서 막히지 않는지 확인한다. 정지 때 폐기한 리프레시 토큰은 해제 후에도 Auth가 거절해야 한다.

로컬에서 Auth에 직접 보낸 내 정보 요청도 정지 중 200이었다. Gateway 필터는 직접 호출에 관여하지 않는다. 배포 전에는 외부 사용자 요청이 반드시 Gateway를 거치는지도 따로 확인해야 한다.

검증한 코드 · [Auth 879bfd2](https://github.com/Hyundai-Autoever-4th-ERP/erp-auth/blob/879bfd21ad869dd006ce35cdf1a2cff4f9b6d195/src/main/java/erp/auth/user/service/UserService.java#L171-L203) · [Gateway 35364d0](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/35364d0fdd5d0f8d317c6fe9ef8188d1738da54f/api-gateway/src/main/java/erp/gateway/AccessTokenGatewayFilterFactory.java#L50-L76) · [Item 62b5002](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/commit/62b5002aca49c30437923ea2e9df4cea761f3dde)

[다음 글 · Gateway가 UP인데 부품 조회는 왜 503일까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-health)
