# 개발 서버 서비스 흐름도

개발 EC2에서 Gateway와 여섯 서비스는 각각 Blue와 Green 슬롯을 가진다. 아래 화살표는 요청이 향하는 방향이다. 각 서비스는 자신의 활성 슬롯에서 요청을 처리하고, 공용 RDS 인스턴스 안의 자기 데이터베이스에 접근한다.

## 브라우저에서 업무 API를 호출할 때

```mermaid
flowchart TD
    client["ERP 프론트 · Swagger UI"] -->|HTTPS| host
    subgraph ec2["개발 EC2"]
        host["호스트 Nginx"] --> gw["활성 Gateway"]
        gw -->|API 경로별 전달| router["공용 내부 Nginx · domain-router"]
        router --> auth["Auth · 인증"]
        router --> item["Item · 부품"]
        router --> inv["Inventory · 재고"]
        router --> proc["Procurement · 구매"]
        router --> sales["Sales · 판매"]
        router --> notif["Notification · 알림"]
    end
    auth & item & inv & proc & sales & notif --> db[("RDS PostgreSQL · 서비스별 DB 6개")]
```

직원이 로그인하면 요청은 Gateway와 내부 Nginx를 거쳐 Auth로 간다. 이후 부품 목록(`GET /api/v1/items`)을 열면 Gateway의 AccessToken 필터가 토큰을 검증하고, Item이 권한을 확인한 뒤 부품 DB에서 목록을 읽는다. 슬롯을 전환해도 브라우저의 API 주소는 같다.

## 서비스에서 다른 서비스를 호출할 때

```mermaid
flowchart LR
    si["Sales · Procurement · Inventory"] -->|부품 조회| itemHost["erp-item:8082"]
    pi["Procurement · Inventory"] -->|내부 알림 발신| notifyHost["erp-notification:8086"]
    itemHost --> router["공용 내부 Nginx"]
    notifyHost --> router
    router -->|부품 요청| item["Item 활성 슬롯"]
    router -->|알림 요청| notify["Notification 활성 슬롯"]
```

두 주소는 같은 내부 Nginx의 서로 다른 진입점이다. 예를 들어 Sales는 Item의 고정 주소로 부품을 조회하며 이 요청은 공개 Gateway를 거치지 않는다. 그림의 발신 서비스 목록은 네트워크에서 허용한 범위다. 내부 알림 발신 시에는 Notification이 발신 서비스와 토큰 주체, 발신 권한도 확인한다.

[Gateway 라우팅 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/api-gateway/src/main/resources/application.yml) · [슬롯과 내부 네트워크 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/compose.blue-green.yaml) · [배포 판정과 복구](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback)
