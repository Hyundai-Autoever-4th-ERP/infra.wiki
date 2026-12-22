# 개발 서버 서비스 흐름도

[통합 Swagger](https://cog-erp.duckdns.org/swagger-ui/index.html) · [API 기본 주소](https://cog-erp.duckdns.org) · [Jenkins](https://cog-jenkins.duckdns.org/)

지점 직원이 부품 목록을 열면 브라우저가 서버에 목록을 요청한다. 이런 요청을 **API 호출**이라고 한다. 담당 서비스로 요청을 보내는 **Gateway**는 로그인 정보가 유효한지, 계정이 정지됐는지 먼저 확인한다. 로그인한 뒤 계정이 정지됐다면 요청은 부품 서비스(Item)에 도착하기 전에 멈춘다.

## 브라우저에서 업무 API를 호출할 때

아래 그림에서 굵은 선은 부품을 조회하는 경로다. 점선은 계정 정지 여부를 확인하거나 로그인 정보를 관리할 때 쓰는 연결이다.

```mermaid
flowchart TD
    client["ERP 화면 · Swagger UI"] ==>|HTTPS| host["웹 서버 Nginx"]
    host ==> gw["Gateway · 요청 검사"]
    gw -.->|사번별 차단 키 확인| redis[("Redis")]
    gw ==>|허용한 요청| router["내부 Nginx · 서비스별 연결"]
    router --> auth["Auth · 인증"]
    auth -.->|토큰 해시·차단 키 관리| redis
    router ==> item["Item · 부품"]
    router --> inv["재고"]
    router --> proc["구매"]
    router --> sales["판매"]
    router --> notif["알림"]
    item ==> db[("PostgreSQL · 업무 DB")]
    auth & inv & proc & sales & notif --> db
```

1. **로그인** — 브라우저가 보낸 요청을 웹 서버(Nginx)가 받아 Gateway로 넘긴다. Gateway는 내부 Nginx를 거쳐 인증 서비스(Auth)에 로그인을 맡긴다.
2. **부품 조회** — 브라우저는 로그인할 때 받은 액세스 토큰을 요청에 붙인다. Gateway는 이 토큰이 유효한지 검사하고 Redis에서 해당 사번의 차단 여부를 확인한다.
3. **목록 반환** — 통과한 요청은 내부 Nginx를 거쳐 부품 서비스(Item)에 도착한다. Item이 직원의 권한을 확인하고 부품 DB에서 목록을 읽어 돌려준다.

개발 서버(EC2)는 이 프로그램들이 실행되는 AWS 가상 서버다. Gateway와 여섯 서비스에는 버전을 번갈아 띄울 두 자리(Blue·Green 슬롯)가 있다. 이 중 현재 요청을 받는 자리를 **활성 슬롯**이라고 부른다. 여섯 서비스는 같은 데이터베이스 서버(RDS) 안에 각각 자기 업무용 데이터베이스(DB)를 하나씩 둔다.

## 계정을 정지하면 어디서 막힐까?

Auth는 계정 상태를 자기 DB에 저장한다. 이미 로그인한 직원의 다음 요청까지 막으려면 Gateway도 정지 사실을 알아야 한다. 두 서비스는 빠르게 정보를 저장하고 읽을 수 있는 Redis를 함께 쓴다.

| Redis에 저장하는 정보 | Auth가 하는 일 | Gateway가 하는 일 |
| --- | --- | --- |
| 리프레시 토큰 해시 · `refresh:{사용자 ID}` | 토큰을 비교할 수 있도록 변환한 값을 저장하고 계정 정지 시 삭제한다. | 이 키를 조회할 권한이 없다. |
| 차단 표시 · `blocked:{사번}` | 정지할 때 만들고 해제할 때 지운다. | 키가 있는지만 확인한다. 있으면 요청을 거절한다. |

액세스 토큰은 업무 요청에 쓰고, 리프레시 토큰은 새 액세스 토큰을 받을 때 쓴다. 정지하면 차단 키가 기존 액세스 토큰의 사용을 막고, 리프레시 토큰 해시를 지워 새 토큰 발급도 막는다.

[Auth의 토큰 해시 저장](https://github.com/Hyundai-Autoever-4th-ERP/erp-auth/blob/main/src/main/java/erp/auth/auth/repository/RefreshTokenStore.java#L22-L35) · [정지·해제 처리](https://github.com/Hyundai-Autoever-4th-ERP/erp-auth/blob/main/src/main/java/erp/auth/user/service/UserService.java#L172-L191) · [Gateway의 차단 확인](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/api-gateway/src/main/java/erp/gateway/auth/AccessBlocklist.java#L22-L25) · [Redis 권한과 배포 검증](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-acl)

## 서비스에서 다른 서비스를 호출할 때

판매 요청서에 품번 두 개를 넣으면 판매 서비스(Sales)가 Item에 두 품번을 한꺼번에 조회한다. 이때는 외부 Gateway를 거치지 않는다. Sales가 내부 주소 `erp-item:8082`로 요청하면 내부 Nginx가 현재 요청을 받는 Item으로 연결한다.

판매는 부품 조회 결과를 기다린다. 주문 승인 알림은 별도로 처리한다. 판매 DB에 전송할 이벤트를 기록하면 판매 전송기가 이를 읽어 알림 서비스로 보낸다. 구매와 재고도 각자 DB와 [전송기](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/outbox/README.md)를 사용한다.

```mermaid
flowchart LR
    sales["Sales · 판매"] -->|품번 두 개 조회| router["내부 Nginx"]
    router -->|부품 조회망| item["Item · 부품"]
    sales -.->|주문 승인| queue["서비스별 DB · Outbox"]
    others["구매 · 재고"] -.->|발주 확정 · 재고 부족 등| queue
    queue -.-> relay["서비스별 전송기"]
    relay -.->|발신자별 알림망| router
    router -.->|이벤트 전달| notify["Notification · 알림"]
```

**어떤 서비스끼리 연결할 수 있을까?** 아래 표는 [개발 서버 네트워크 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/compose.blue-green.yaml)에서 허용한 연결 범위다. 자기 자신과 외부 요청을 중계하는 Gateway는 뺐다. API가 배포됐는지, 호출 권한이 있는지는 별도로 확인한다.

| 호출 대상 | 내부 주소 | 이 주소에 연결되는 업무 서비스 |
| --- | --- | --- |
| Auth | `erp-auth:8081` | 공통망의 Inventory · Procurement · Sales |
| Inventory | `erp-inventory:8083` | 공통망의 Auth · Procurement · Sales |
| Procurement | `erp-procurement:8084` | 공통망의 Auth · Inventory · Sales |
| Sales | `erp-sales:8085` | 공통망의 Auth · Inventory · Procurement |
| Item | `erp-item:8082` | Sales · Procurement · Inventory |
| Notification | `erp-notification:8086` | Sales · Procurement · Inventory |

예를 들어 구매 서비스가 재고 API를 호출할 때 기본 주소는 `http://erp-inventory:8083`이다. 내부 알림을 보낼 때는 발신 서비스용 토큰이 필요하다. Notification이 발신 서비스와 토큰의 주체가 일치하는지, 전송 권한이 있는지 검사한다.

### 서비스 간 동기 HTTP 호출은 RestClient로

Sales는 Item의 응답이 도착해야 요청서 작성을 이어갈 수 있다. 이런 방식을 **동기 호출**이라고 한다. Spring의 RestClient를 사용해 호출하는 쪽인 Sales에 다음과 같이 구현했다.

1. `ItemClient.findBySkus(...)`처럼 업무 메서드를 인터페이스로 정의하고, HTTP 요청은 `HttpItemClient`에 모은다. [Sales 인터페이스](https://github.com/Hyundai-Autoever-4th-ERP/erp-sales/blob/f3c4d46/src/main/java/erp/sales/client/item/ItemClient.java) · [RestClient 의존성](https://github.com/Hyundai-Autoever-4th-ERP/erp-sales/blob/f3c4d46/build.gradle#L27)
2. `RestClient.Builder`에 내부 고정 주소와 타임아웃을 설정한다. Sales의 `ITEM_SERVICE_URL` 기본값은 `http://erp-item:8082`이고, 연결은 3초, 응답은 5초까지 기다린다. [주소 설정](https://github.com/Hyundai-Autoever-4th-ERP/erp-sales/blob/f3c4d46/src/main/resources/application.yaml#L26) · [클라이언트 생성](https://github.com/Hyundai-Autoever-4th-ERP/erp-sales/blob/f3c4d46/src/main/java/erp/sales/client/item/HttpItemClient.java#L31-L45)
3. 호출할 API의 인증·오류 규약을 확인한다. Sales의 부품 조회는 로그인 사용자의 Bearer 토큰을 전달하고, Item의 401은 401로, 연결 실패·타임아웃은 503으로 응답한다. 내부 알림 발신에는 발신 서비스 토큰을 사용한다. [Sales 요청·오류 처리](https://github.com/Hyundai-Autoever-4th-ERP/erp-sales/blob/f3c4d46/src/main/java/erp/sales/client/item/HttpItemClient.java#L61-L96)

[Gateway 라우팅 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/api-gateway/src/main/resources/application.yml) · [슬롯과 내부 네트워크 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/compose.blue-green.yaml) · [배포 판정과 복구](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback)

**다음 글** · [부품 조회부터 새 버전 배포까지](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/infrastructure-walkthrough)
