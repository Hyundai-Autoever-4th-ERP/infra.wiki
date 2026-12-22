# 같은 Redis를 사용하면서 권한은 어떻게 분리할까?

직원 계정을 정지하면 인증 서비스(Auth)는 Redis에 사번별 차단 표시를 남긴다. 부품 조회 요청을 받은 Gateway가 알아야 하는 건 한 가지다. **이 사번에 차단 표시가 있는가?**

그래서 Auth와 Gateway는 같은 Redis에 서로 다른 계정으로 접속한다. Gateway는 차단 표시가 있는지만 확인할 수 있다. 다른 직원의 로그인 정보를 읽거나 직접 계정을 정지할 권한은 없다.

## 개발 서버에 적용한 결과

2026년 12월 15일 [전용 계정과 네트워크 설정 #53](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/53)을 적용하고 [차단 필터 #54](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/54)를 배포했다. [첫 배포 #39](https://cog-jenkins.duckdns.org/job/erp-dev-release/39/)에서 차단 표시가 있는 직원의 요청을 막는지 확인했다.

[배포 #40](https://cog-jenkins.duckdns.org/job/erp-dev-release/40/)에서는 임시 직원 계정을 실제로 정지하고, 요청을 받는 Gateway를 Blue에서 Green으로 바꿨다. 직원은 로그인할 때 받은 **같은 액세스 토큰**으로 부품과 내 정보 등 여섯 곳을 조회했다.

| 확인 시점 | 여섯 곳의 응답 |
| --- | --- |
| 정지 전 | 모두 200 · 조회 성공 |
| 계정 정지 직후 | 모두 403 · 계정 정지 |
| Green으로 전환한 뒤 | 모두 403 · 차단 유지 |
| 정지 해제 후 | 모두 200 · 조회 성공 |

두 버전이 같은 Redis를 보기 때문에 전환 직후에도 차단이 유지됐다. **정지 전에 발급받은 리프레시 토큰은 해제 후에도 쓸 수 없었다.** [여섯 요청의 경로와 검증 순서](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-blocklist-benchmark#개발-서버에서-정지부터-해제까지)

## 두 서비스가 읽고 쓰는 정보

| 정보 | Auth | Gateway |
| --- | --- | --- |
| `refresh:{사용자 ID}` | 새 액세스 토큰을 발급할 때 비교할 리프레시 토큰 해시를 저장한다. 계정 정지 시 지운다. | 키가 있는지도 조회할 수 없다. |
| `blocked:{사번}` | 정지 시 만들고 해제 시 지운다. 유효 시간은 액세스 토큰과 같은 10분이다. | 키가 있으면 요청을 차단한다. 값을 읽거나 바꿀 수 없다. |

차단 표시는 정지 전에 나온 액세스 토큰이 모두 만료될 때까지만 필요하다. 표시가 사라져도 계정 상태는 Auth의 DB에 남는다. 관리자가 정지를 풀기 전까지는 다시 로그인할 수 없다.

[Auth의 리프레시 토큰 저장](https://github.com/Hyundai-Autoever-4th-ERP/erp-auth/blob/main/src/main/java/erp/auth/auth/repository/RefreshTokenStore.java) · [차단 키 생성과 삭제](https://github.com/Hyundai-Autoever-4th-ERP/erp-auth/blob/main/src/main/java/erp/auth/auth/repository/AccessBlocklistStore.java) · [Gateway의 차단 확인](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/api-gateway/src/main/java/erp/gateway/auth/AccessBlocklist.java)

## 같은 키를 두고 EXISTS는 되고 GET은 안 된다

Redis의 접근 제어 목록(ACL)은 계정마다 사용할 수 있는 명령과 키를 정한다. Gateway 전용 계정 `gateway`에는 `blocked:*` 범위에서 존재 여부를 묻는 `EXISTS`만 허용했다. 아래는 **로컬에서 전용 계정으로** 확인한 결과다.

| Gateway 계정으로 실행한 명령 | 로컬 결과 | 의미 |
| --- | --- | --- |
| `EXISTS blocked:probe` | 등록 전 0, 등록 후 1 | 차단 여부를 확인할 수 있다. |
| `GET blocked:probe` | NOPERM | 차단 키의 값은 읽을 수 없다. |
| `SET blocked:probe 1` | NOPERM | 차단 키를 만들 수 없다. |
| `EXISTS refresh:probe` | NOPERM | 리프레시 토큰의 존재 여부도 알 수 없다. |

마지막 줄에서 기대한 응답은 `NOPERM`(권한 없음)이다. 0이 돌아오면 키는 없지만 조회 자체는 허용된 셈이다. 그래서 [권한 테스트](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/ci/gateway/test-gateway-redis.sh)는 거절 응답까지 검사한다.

## Blue와 Green은 어디에 연결할까?

```mermaid
flowchart LR
    auth["Auth · Blue와 Green"] -->|auth-cache| redis[("같은 Redis")]
    gw["Gateway · Blue와 Green"] -->|gateway-cache| redis
```

[개발 서버 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/compose.dev.yaml#L8-L59)에서 Redis는 두 내부 네트워크에 연결된다. Redis 포트는 서버 외부에 공개하지 않는다.

<details>
<summary>운영자용 · 두 슬롯의 연결 설정과 최초 적용 시 주의점</summary>

- 두 Gateway 슬롯은 [네트워크를 공유](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/compose.blue-green.yaml#L7-L11)한다. 그래서 `gateway-cache`를 [공유 컨테이너](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/compose.blue-green.yaml#L48-L54)에 연결한다.
- [배포 준비 스크립트](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/deploy/bootstrap/prepare-gateway-redis.sh)는 `GATEWAY_REDIS_PASSWORD`가 없을 때만 생성한다. Auth와 같은 비밀번호를 쓰면 중단한다. 기존 데이터 볼륨을 유지한 채 Redis 컨테이너를 다시 만들기 때문에 최초 적용 시 연결이 잠시 끊길 수 있다.
- Gateway에만 제한된 권한을 적용했다. Auth는 기존 `default` 계정의 넓은 권한을 유지한다. Auth 권한을 줄이려면 토큰 재발급에 쓰는 명령도 점검해야 한다.

</details>

[차단을 확인한 403과 확인에 실패한 503](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-health) · [요청마다 Redis를 조회하는 비용](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-blocklist-benchmark)
