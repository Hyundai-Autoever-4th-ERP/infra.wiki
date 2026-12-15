# 같은 Redis를 사용하면서 권한은 어떻게 분리할까?

직원 한 명을 정지하면 Auth는 Redis에서 두 가지 일을 한다. 기존 리프레시 토큰을 지우고, 사번으로 차단 키를 만든다. Gateway가 부품 조회 요청을 받을 때 필요한 정보는 이 중 하나뿐이다. **이 사번의 차단 키가 있는가?**

[인프라 PR #53](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/53)에서는 이 질문에만 답할 수 있는 Redis 계정을 만들었다. 아래는 2026년 12월 15일 로컬에서 확인한 구성이다. 개발 서버에는 아직 적용하기 전이다.

## 같은 키를 두고 EXISTS는 되고 GET은 안 된다

Auth는 기존 계정으로 `refresh:{사용자 ID}`와 `blocked:{사번}`을 관리한다. Gateway 전용 계정 `gateway`에는 Redis 접근 제어 목록(ACL)으로 키 범위 `~blocked:*`와 명령 `+exists`를 허용했다. 계정별 비밀번호도 따로 둔다.

| Gateway 계정으로 실행한 명령 | 로컬 결과 | 의미 |
| --- | --- | --- |
| `EXISTS blocked:probe` | 등록 전 0, 등록 후 1 | 차단 여부를 확인할 수 있다. |
| `GET blocked:probe` | NOPERM | 차단 키의 값은 읽을 수 없다. |
| `SET blocked:probe 1` | NOPERM | Gateway가 직원을 정지시킬 수 없다. |
| `EXISTS refresh:probe` | NOPERM | 리프레시 토큰의 존재 여부도 알 수 없다. |

마지막 줄에서 기대한 응답은 `NOPERM`이다. 0이 돌아오면 지금 키가 없다는 뜻이고, 조회 자체는 허용된 셈이다. 그래서 [권한 테스트](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/ed9d0e3760f716f7154f62637dbbeac4cbe6692b/ci/test-gateway-redis.sh)에서 거절 응답까지 검사한다.

## Blue와 Green은 어디에 연결할까?

[Compose 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/ed9d0e3760f716f7154f62637dbbeac4cbe6692b/compose.dev.yaml#L8-L65)에서 Redis는 두 내부 네트워크에 참여한다. Auth는 `auth-cache`로, Gateway는 `gateway-cache`로 같은 Redis에 접속한다. Redis 포트는 호스트에 공개하지 않는다.

`gateway-blue`와 `gateway-green`은 [`network_mode: service:gateway`](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/ed9d0e3760f716f7154f62637dbbeac4cbe6692b/compose.blue-green.yaml#L7-L11)로 네트워크를 공유한다. 그래서 `gateway-cache`는 [두 슬롯이 공유하는 컨테이너](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/ed9d0e3760f716f7154f62637dbbeac4cbe6692b/compose.blue-green.yaml#L48-L54)에 연결한다. 각 슬롯의 애플리케이션은 전용 계정으로 Redis에 접속한다.

## 처음 적용할 때 주의할 점

[배포 준비 스크립트](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/ed9d0e3760f716f7154f62637dbbeac4cbe6692b/deploy/prepare-gateway-redis.sh)는 `GATEWAY_REDIS_PASSWORD`가 없을 때만 생성한다. Auth와 비밀번호가 같으면 작업을 중단한다. 기존 데이터 볼륨을 유지한 채 Redis 컨테이너를 다시 만들기 때문에 처음 권한을 적용할 때는 연결이 잠시 끊길 수 있다.

슬롯을 전환하기 전에 전용 계정으로 위 표의 허용·거절 결과를 확인한다. 이어서 테스트 계정을 정지하고 두 슬롯에서 같은 토큰으로 부품을 조회해 본다. 두 곳 모두 403이 나와야 한다. [503과 403을 구분하는 방법](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-health)도 함께 참고하면 된다.

이 구성에서 권한을 줄인 대상은 Gateway다. Auth는 기존 `default` 계정의 넓은 권한을 유지한다. Auth 계정까지 최소 권한으로 바꾸려면 토큰 재발급 때 사용하는 명령도 따로 점검해야 한다.
