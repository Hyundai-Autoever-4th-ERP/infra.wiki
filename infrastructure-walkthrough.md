# 부품 한 건을 조회하는 동안 새 버전이 배포된다면?

지점 직원이 부품 목록을 열었다. 마침 팀원이 부품 서비스의 새 버전을 배포하고 있다. **직원은 같은 주소를 계속 쓴다.** 서버 안에서 어느 버전이 새 요청을 받을지만 바꾸기 때문이다.

[전체 서비스 흐름도](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-architecture)에서 본 여섯 서비스 중 여기서는 부품 서비스(Item) 하나만 따라간다.

## 1. 사용자가 ERP에서 부품을 조회하면

직원이 로그인한 뒤 부품 목록을 여는 상황이다. 화면에서 서버로 보내는 요청은 `GET /api/items` 한 건이다.

통합 Swagger에는 `/api/items`가 보인다. Gateway는 이 경로를 `/api/v1/items`로 바꿔 Item에 전달한다. 기존 클라이언트는 버전이 포함된 주소도 계속 쓸 수 있다.

```mermaid
flowchart TD
    screen["부품 목록 요청"] --> web["외부 Nginx"]
    web --> gw["Gateway · 토큰 검사"]
    gw -->|유효한 토큰| redis[("Redis · 사번별 차단 키 조회")]
    redis --> gate{"차단 키가 있나?"}
    gate -->|없음| router["내부 Nginx · 현재 버전 선택"]
    gate -->|있음| stop["403 · 요청 거절"]
    router --> item["Item · 직원 권한 확인"]
    item --> db[("부품 DB · 목록 조회")]
```

**Nginx가 왜 두 번 나올까?** 외부 Nginx는 인터넷에서 받은 요청을 현재 사용 중인 Gateway에 연결한다. 내부 Nginx는 Gateway가 고른 서비스의 현재 버전에 연결한다. 예를 들어 Item을 새 버전으로 바꿔도 Gateway는 계속 `erp-item:8082`로 요청할 수 있다.

**로그인한 직원도 왜 다시 확인할까?** 로그인한 뒤에 관리자가 계정을 정지할 수 있다. 인증 서비스(Auth)는 정지할 때 Redis에 사번별 차단 표시를 남긴다. Gateway는 부품 조회 요청을 받을 때마다 유효한 토큰의 사번으로 이 표시를 확인한다.

| 상황 | 직원에게 돌아오는 결과 |
| --- | --- |
| 액세스 토큰이 없거나 만료됨 | 401 · 유효한 토큰이 필요하다. |
| 로그인 이후 계정이 정지됨 | 403 `ACCOUNT_SUSPENDED` · Item으로 전달하지 않는다. |
| Redis에서 차단 여부를 확인하지 못함 | 503 `AUTH_UNAVAILABLE` · 확인할 수 없어 요청을 멈춘다. |
| 검사를 통과하고 Item의 조회 권한도 있음 | 200 · 부품 목록을 받는다. 조회 결과가 비어도 성공이다. |

### 직접 확인하기

[통합 Swagger](https://cog-erp.duckdns.org/swagger-ui/index.html)는 브라우저에서 API 설명을 읽고 직접 요청을 보낼 수 있는 화면이다.

1. 부품 문서를 연다. 이때 Gateway는 `/docs/item`을 Item의 `/v3/api-docs`로 연결한다.
2. [로그인하고 토큰을 등록한 뒤](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-auth-token) `GET /api/items`를 실행한다.
3. 응답이 200이고 `data.content`에 목록이 들어오는지 확인한다. 문서가 열려도 두 번째 요청은 토큰과 차단 상태에 따라 거절될 수 있다.

<details>
<summary>개발자용 · 요청 경로와 인증 코드</summary>

- [외부 Nginx 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/deploy/nginx/cog-erp.conf) · [Gateway 라우팅 규칙](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/api-gateway/src/main/resources/application.yml) · [Swagger 초기화](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/api-gateway/src/main/resources/static/swagger-ui/init.js)
- [토큰 검증과 요청 거절](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/api-gateway/src/main/java/erp/gateway/auth/AccessTokenGatewayFilterFactory.java) · [Redis에서 차단 키 조회](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/api-gateway/src/main/java/erp/gateway/auth/AccessBlocklist.java)
- [Auth는 리프레시 토큰 해시를 Redis에 저장한다](https://github.com/Hyundai-Autoever-4th-ERP/erp-auth/blob/main/src/main/java/erp/auth/auth/repository/RefreshTokenStore.java#L22-L35). 새 액세스 토큰을 발급할 때 쓰는 값이다. Gateway는 [별도 계정](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-acl)으로 차단 키의 존재 여부만 확인한다.

</details>

### 판매 요청서를 작성할 때도 같은 경로일까?

직원이 품번 두 개를 담아 판매 요청서를 보내면, 판매 서비스(Sales)가 두 품번을 모아 Item에 한 번에 조회한다. 이때 Sales는 직원 토큰을 함께 보내고 **내부 Nginx를 통해** Item에 연결한다. 브라우저에서 부품 목록이 열려도 Sales가 쓰는 내부 연결은 따로 확인해야 한다.

판매·구매·재고의 알림은 각 서비스의 전송기가 Outbox를 읽어서 내부망으로 보낸다. 이때는 발신 서비스를 식별하는 토큰을 쓴다.

[Sales의 부품 조회 코드](https://github.com/Hyundai-Autoever-4th-ERP/erp-sales/blob/f3c4d46/src/main/java/erp/sales/client/item/HttpItemClient.java) · [서비스별 연결 범위와 호출 예제](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-architecture#서비스-간-동기-http-호출은-restclient로)

## 2. 팀원이 새 버전을 배포하면

부품 서비스는 두 자리 중 한 곳에서 요청을 처리한다. 각 자리를 **슬롯**이라고 부르고, 구분하기 위해 Blue와 Green이라는 이름을 붙였다. 지금은 Blue가 요청을 받고 있다고 가정하자.

```mermaid
flowchart TD
    start["Blue가 요청을 처리한다"] --> newslot["Green에 새 버전을 띄운다"]
    newslot --> ready{"조회 성공?"}
    ready -->|아니요| keep["Blue를 계속 사용한다"]
    ready -->|예| switcher["새 요청을 Green으로 보낸다"]
    switcher --> check{"공개 주소도 정상?"}
    check -->|아니요| back["Blue로 복원 후 재검사"]
    check -->|예| finish["기존 요청 완료 후 Blue 중지"]
```

이렇게 기존 버전이 일하는 동안 다른 자리에 새 버전을 띄워 확인하는 방식을 **블루·그린 배포**라고 한다. 다음 배포에서는 두 색의 역할이 바뀐다.

| 시점 | 부품 서비스에서 확인하는 것 |
| --- | --- |
| 전환 전 | Blue가 정상인지 확인하고 Green을 직접 호출한다. 직원의 요청은 계속 Blue가 받는다. |
| 전환 직후 | 직원이 쓰는 주소에서 부품 문서를 연다. 200 응답과 함께 `X-ERP-Item-Slot: green`이 오는지 보고, 부품 목록도 조회한다. |
| 확정 전 | 판매 서비스가 쓰는 내부망에서도 부품 조회를 확인한다. 이전 버전이 처리하던 요청이 끝나면 새 버전을 기록하고 Blue를 중지한다. |

부품 서비스를 배포할 때는 **내부 Nginx**의 연결 대상을 바꾼다. Gateway 자체를 배포할 때는 **외부 Nginx**가 연결하는 포트를 바꾸고, Jenkins에서 Swagger로 API를 직접 실행해 본 뒤 확정한다.

<details>
<summary>개발자용 · Jenkins에서 EC2까지 배포 한 건 따라가기</summary>

1. [도메인 공통 파이프라인](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/vars/erpService.groovy) 또는 [수동 배포 작업](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/Jenkinsfile.dev)이 지정한 버전을 빌드하고 검사한다.
2. [배포 요청 스크립트](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/resources/erp/deploy-dev.sh)가 테스트를 통과한 프로그램을 컨테이너 이미지로 묶어 AWS 이미지 저장소(ECR)에 올린다. 이미지 내용을 식별하는 값인 다이제스트와 서비스 이름을 AWS의 원격 명령 서비스(SSM)로 개발 서버(EC2)에 전달한다.
3. [EC2 배포 스크립트](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/deploy/deploy-service.sh)가 [슬롯 전환 코드](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/deploy/blue-green.py)를 실행한다. 메모리 여유와 기존 슬롯 상태를 확인하고 [Docker Compose](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/compose.blue-green.yaml)로 새 슬롯을 띄운다. 이미지가 일치하는지 확인하고 Nginx 설정은 문법 검사 후 적용한다.
4. [배포 중 API 검사](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/deploy/check-dev-api.sh)는 응답 코드와 본문을 확인한다. [슬롯 전환 자동 테스트](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/ci/deploy/test-blue-green.py)는 이 배포 로직 자체를 시험한다.

</details>

## 증상에서 다음 문서 찾기

| 보이는 증상 | 다음에 확인할 것 |
| --- | --- |
| Swagger는 열리는데 부품 목록이 401 또는 403이다 | [로그인 토큰과 직원 권한](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-auth-token) |
| 서버 상태가 정상인데 유효한 토큰을 붙이면 503이다 | [Gateway와 Redis 연결](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-health) |
| 판매 요청서를 만들 때만 부품 조회가 실패한다 | [Sales의 내부 주소와 토큰 전달](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-architecture#서비스-간-동기-http-호출은-restclient로) |
| 배포가 도중에 멈췄다 | [Jenkins 마지막 로그에 따른 복구 순서](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/jenkins-deployment-recovery) |
| 배포한 버전이 실제로 응답하는지 궁금하다 | [응답 헤더와 배포 판정 기준](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback) |

**다음 글** · [계정을 정지했는데 왜 내 정보는 계속 보였을까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-suspended-account)
