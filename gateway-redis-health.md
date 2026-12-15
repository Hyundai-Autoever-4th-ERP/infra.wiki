# Gateway가 UP인데 부품 조회는 왜 503일까?

Gateway가 상태 확인 요청(헬스체크)에 `UP`이라고 응답했다. 직원도 부품을 조회할 수 있을까?

로컬에서 Redis를 멈추고 Gateway에 요청을 세 번 보냈다. 헬스체크는 200, 토큰 없이 보낸 부품 조회는 401이었다. 마지막으로 방금 전까지 쓰던 유효한 토큰을 붙였더니 503이 돌아왔다. **토큰을 붙여야 비로소 장애가 보였다.**

2026년 12월 15일에 [Gateway #54](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/54)와 [인프라 #53](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/53)을 조합해 로컬에서 재현했다. Gateway와 Redis는 실제로 띄우고, Item 자리에는 요청이 도착하면 무조건 204를 돌려주는 Nginx를 뒀다. 이 실험에서 204는 요청이 Gateway를 통과했다는 뜻이다.

## Redis를 멈춘 뒤 두 슬롯의 응답

Blue와 Green은 같은 Gateway를 두 곳에 띄워 배포할 때 번갈아 사용하는 자리다. 두 곳 모두 같은 Redis에서 계정의 정지 여부를 확인한다.

| 요청 | Blue | Green | 확인한 내용 |
| --- | --- | --- | --- |
| `GET /actuator/health` | 200 · UP | 200 · UP | Gateway가 헬스체크에 응답했다. |
| `GET /api/v1/items` · 토큰 없음 | 401 | 401 | 토큰 검사에서 요청을 거절했다. |
| `GET /api/v1/items` · 유효한 토큰 | 503 | 503 | 두 응답 모두 `AUTH_UNAVAILABLE`이었다. |

[Gateway 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/35364d0fdd5d0f8d317c6fe9ef8188d1738da54f/api-gateway/src/main/resources/application.yml#L154-L159)에서 Redis 상태를 헬스체크 집계에서 뺐다. Redis 없이 Gateway 이미지가 기동하는지 CI에서 따로 확인하기 위해서다.

[요청을 처리하는 코드](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/35364d0fdd5d0f8d317c6fe9ef8188d1738da54f/api-gateway/src/main/java/erp/gateway/AccessTokenGatewayFilterFactory.java#L50-L76)를 보면 토큰이 없거나 만료됐을 때는 Redis에 물어볼 일이 없다. 유효한 토큰이 들어오면 그때 사번으로 차단 키가 있는지 확인한다. [조회 제한 시간은 1초](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/35364d0fdd5d0f8d317c6fe9ef8188d1738da54f/api-gateway/src/main/java/erp/gateway/AccessBlocklist.java#L13-L25)다. 연결에 실패하거나 제한 시간을 넘기면 정지 여부를 판단할 수 없어서 요청을 거절한다.

실험 중에는 Redis가 정상일 때 차단 키를 추가했다가 지워 보기도 했다. 두 슬롯 모두 204에서 403으로 바뀌었고 Green을 재시작해도 403이었다. 키를 지우자 204로 돌아왔다. **403 `ACCOUNT_SUSPENDED`는 계정이 정지됐다는 뜻이다. 503 `AUTH_UNAVAILABLE`은 정지 여부를 확인할 수 없다는 뜻이다.**

## 배포할 때 무엇을 확인할까?

1. 새 슬롯의 헬스체크가 `UP`이면 정상 직원의 토큰으로 부품 한 건을 조회한다. 실제 Item에서는 200과 목록 응답을 기대한다. [배포 검사 스크립트](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/ed9d0e3760f716f7154f62637dbbeac4cbe6692b/deploy/check-dev-api.sh)에도 인증을 거치는 업무 요청이 들어 있다.
2. 503이면 응답 본문에서 `AUTH_UNAVAILABLE`을 먼저 찾는다. 이 코드가 있으면 [Grafana에서 Gateway 지표 수집과 Redis 조회 상태](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/grafana-prometheus)를 차례로 확인하고 같은 시각의 Gateway 로그와 대조한다. 모든 503을 Redis 장애로 보면 다른 서비스의 오류를 놓칠 수 있다.
3. 한 슬롯에서만 실패하면 두 슬롯의 Redis 주소와 계정 설정을 비교한다. 양쪽 모두 실패하면 공유하는 Redis 상태와 [전용 계정 권한](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-acl)을 함께 확인한다. 문제가 풀린 뒤 같은 요청을 다시 보낸다.

[로컬 검증 스크립트](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/ed9d0e3760f716f7154f62637dbbeac4cbe6692b/ci/test-gateway-redis.sh)는 격리된 Compose 프로젝트에서 차단·해제·재시작과 Redis 중단 시 503을 확인한다. 위 표의 헬스체크와 토큰 없는 조회는 이번에 로컬에서 추가로 호출했다. 공유 개발 서버에서 Redis를 중단할 필요는 없다.
