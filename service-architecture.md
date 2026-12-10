# 개발 서버 서비스 흐름도

[통합 Swagger](https://cog-erp.duckdns.org/swagger-ui/index.html) · [API 기본 주소](https://cog-erp.duckdns.org) · [Jenkins](https://cog-jenkins.duckdns.org/)

지점 직원이 화면에서 부품 목록을 열면 브라우저는 부품을 조회해 달라는 요청(API 호출)을 보낸다. 아래 그림에서 화살표를 따라가면 요청을 처음 받는 웹 서버(Nginx), 주소를 보고 담당 서비스를 고르는 관문(Gateway), 실제 부품 정보를 읽는 서비스(Item)를 차례로 볼 수 있다.

개발 EC2는 이 프로그램들이 실행되는 AWS 가상 서버다. Gateway와 여섯 업무 서비스에는 각각 두 버전을 번갈아 띄울 자리인 **Blue·Green 슬롯**이 있다. 현재 요청을 받는 자리가 **활성 슬롯**이다. 업무 데이터는 AWS가 관리하는 PostgreSQL 서버(RDS) 한 대에 두고, 서비스마다 자기 데이터베이스를 사용한다.

## 브라우저에서 업무 API를 호출할 때

```mermaid
flowchart TD
    client["ERP 프론트 · Swagger UI"] -->|HTTPS| host
    subgraph ec2["개발 EC2"]
        host["호스트 Nginx"] --> gw["활성 Gateway"]
        gw -->|API 경로별 전달| router["공용 내부 Nginx · domain-router"]
        router --> auth["Auth · 인증"]
        auth -.->|Auth 전용망 · 연결 준비| redis[("Redis · redis:6379")]
        router --> item["Item · 부품"]
        router --> inv["Inventory · 재고"]
        router --> proc["Procurement · 구매"]
        router --> sales["Sales · 판매"]
        router --> notif["Notification · 알림"]
    end
    auth & item & inv & proc & sales & notif --> db[("RDS PostgreSQL · 서비스별 DB 6개")]
```

직원이 로그인하면 요청은 Gateway와 내부 Nginx를 거쳐 Auth로 간다. 이후 부품 목록(`GET /api/v1/items`)을 열면 Gateway의 AccessToken 필터가 토큰을 검증하고, Item이 권한을 확인한 뒤 부품 DB에서 목록을 읽는다. 슬롯을 전환해도 브라우저의 API 주소는 같다.

Auth의 Blue·Green 슬롯은 전용 내부망에서 `redis:6379` 한 대를 공유한다. 점선은 배포된 Redis 접속 경로다. Auth는 로그인을 유지하면서 새 액세스 토큰을 받는 데 쓰는 Refresh Token의 해시를 PostgreSQL의 `refresh_token` 테이블에 저장한다. [개발 서버 Redis 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/compose.dev.yaml)

## 서비스에서 다른 서비스를 호출할 때

여섯 서비스 모두 내부 고정 주소가 있다. 업무 서비스에서 호출할 때는 발신 서비스가 연결된 네트워크에 따라 도달할 수 있는 주소가 달라진다. 아래 화살표는 현재 Compose에서 가능한 호출 경로를 나타낸다. 개별 업무 기능의 구현·배포 여부는 해당 서비스에서 확인한다.

```mermaid
flowchart LR
    common["Auth · Inventory · Procurement · Sales"] -->|공통망| router["공용 내부 Nginx 한 개"]
    itemCallers["Sales · Procurement · Inventory"] -->|부품 조회망| router
    notifyCallers["Procurement · Inventory"] -->|발신자별 알림망| router
    router -->|공통망으로 들어온 요청| commonTargets["Auth · Inventory · Procurement · Sales 활성 슬롯"]
    router -->|부품 조회망으로 들어온 요청| item["Item 활성 슬롯"]
    router -->|알림망으로 들어온 요청| notify["Notification 활성 슬롯"]
```

| 호출 대상 | 내부 주소 | 이 주소에 연결되는 업무 서비스 |
| --- | --- | --- |
| Auth | `erp-auth:8081` | 공통망의 Inventory · Procurement · Sales |
| Inventory | `erp-inventory:8083` | 공통망의 Auth · Procurement · Sales |
| Procurement | `erp-procurement:8084` | 공통망의 Auth · Inventory · Sales |
| Sales | `erp-sales:8085` | 공통망의 Auth · Inventory · Procurement |
| Item | `erp-item:8082` | Sales · Procurement · Inventory |
| Notification | `erp-notification:8086` | Procurement · Inventory |

표에는 자기 자신과 외부 요청을 중계하는 Gateway를 제외했다. 예를 들어 Procurement에서 Inventory의 API를 연동하면 `http://erp-inventory:8083`을 기본 주소로 쓸 수 있다. 실제 호출에는 배포된 API 경로와 그 API가 요구하는 권한이 필요하다. 내부 알림 발신의 경우 Notification이 발신 서비스와 토큰 주체, 발신 권한도 확인한다.

### 서비스 간 동기 HTTP 호출은 RestClient로

RestClient는 서버 코드에서 다른 서비스의 API를 호출하는 Spring 도구다. **동기 호출**이란 여기서 Sales가 Item의 응답을 받은 뒤에야 요청서 작성을 이어간다는 뜻이다. 새 연동은 **호출하는 서비스**에 구현한다. 예를 들어 Sales는 요청서에 담긴 품번(SKU)을 모아 Item에 한 번의 조회 요청(GET)으로 보낸다.

1. `ItemClient.findBySkus(...)`처럼 업무 메서드를 인터페이스로 정의하고, HTTP 요청은 `HttpItemClient`에 모은다. [Sales 인터페이스](https://github.com/Hyundai-Autoever-4th-ERP/erp-sales/blob/f3c4d46/src/main/java/erp/sales/client/item/ItemClient.java) · [RestClient 의존성](https://github.com/Hyundai-Autoever-4th-ERP/erp-sales/blob/f3c4d46/build.gradle#L27)
2. `RestClient.Builder`에 내부 고정 주소와 타임아웃을 설정한다. Sales의 `ITEM_SERVICE_URL` 기본값은 `http://erp-item:8082`이고, 연결은 3초, 응답은 5초까지 기다린다. [주소 설정](https://github.com/Hyundai-Autoever-4th-ERP/erp-sales/blob/f3c4d46/src/main/resources/application.yaml#L26) · [클라이언트 생성](https://github.com/Hyundai-Autoever-4th-ERP/erp-sales/blob/f3c4d46/src/main/java/erp/sales/client/item/HttpItemClient.java#L31-L45)
3. 호출할 API의 인증·오류 규약을 확인한다. Sales의 부품 조회는 로그인 사용자의 Bearer 토큰을 전달하고, Item의 401은 401로, 연결 실패·타임아웃은 503으로 응답한다. 내부 알림 발신에는 발신 서비스 토큰을 사용한다. [Sales 요청·오류 처리](https://github.com/Hyundai-Autoever-4th-ERP/erp-sales/blob/f3c4d46/src/main/java/erp/sales/client/item/HttpItemClient.java#L61-L96)

[Gateway 라우팅 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/api-gateway/src/main/resources/application.yml) · [슬롯과 내부 네트워크 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/compose.blue-green.yaml) · [배포 판정과 복구](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback)
