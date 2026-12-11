# 개발 EC2 인프라 상세 해설

지점 직원이 부품 목록을 열 때 쓰는 주소는 하나다. 그 뒤에서는 게이트웨이가 요청을 부품 서비스에 전달하고, 부품 서비스가 자기 데이터베이스에서 목록을 읽는다. 팀원이 부품 서비스의 새 버전을 배포해도 직원이 쓰는 주소는 그대로다. **업무별로 요청을 나누는 곳**과 **지금 요청을 받을 버전을 고르는 곳**을 따로 두었기 때문이다.

## 1. 사용자가 ERP에서 부품을 조회하면

**Nginx**는 외부 요청을 처음 받는 웹 서버입니다. **API 게이트웨이**는 요청 주소를 보고 어느 서비스로 보낼지 정하고, 보호된 경로에서는 접근 토큰을 검증합니다. 예를 들어 부품 목록을 요청하면 내부 라우터가 부품 서비스로 전달하고, 부품 서비스가 데이터베이스에서 목록을 읽습니다.

```mermaid
flowchart TD
    user["ERP 화면 또는 Swagger 사용자"] -->|HTTPS 요청| nginx["개발 서버의 Nginx"]
    nginx --> gateway["API 게이트웨이"]
    gateway -->|토큰 검증| token["접근 토큰 검증 필터"]
    gateway -->|요청 경로에 따라 전달| router["내부 서비스 라우터"]
    swagger["통합 API 문서 화면 · Swagger UI"] -->|서비스별 문서 조회| nginx

    router --> auth["인증"]
    router --> item["부품"]
    router --> inventory["재고"]
    router --> procurement["구매"]
    router --> sales["판매"]
    router --> notification["알림"]

    auth & item & inventory & procurement & sales & notification -->|조회·저장| db[("RDS PostgreSQL · 서비스별 DB")]
    auth -.->|전용망으로 연결| redis[("인증용 Redis")]
    sales -->|부품 조회 요청| router
    procurement -.->|알림 전송 경로| router
```

### 부품 조회 한 건 따라가기

1. **브라우저 → 호스트 Nginx.** 개발 EC2는 서비스가 실행되는 가상 서버다. 이 서버의 입구인 Nginx가 HTTPS 연결을 받고, API 요청을 현재 사용 중인 게이트웨이로 넘긴다.
2. **게이트웨이 → 내부 라우터.** 게이트웨이는 `GET /api/v1/items`를 부품 서비스 경로로 인식한다. 이 경로에는 `AccessToken` 필터가 적용된다. 요청에 담긴 접근 토큰을 검증한 뒤 부품 서비스의 고정 주소로 보낸다. 로그인과 API 문서 조회에는 각각 별도의 경로 규칙이 있다.
3. **내부 라우터 → 부품 서비스.** 고정 주소 `erp-item:8082`로 들어온 요청을 내부 Nginx가 현재 사용 중인 부품 컨테이너로 연결한다. 부품 서비스는 직원의 권한을 확인하고 자기 DB를 조회한다. 서비스 여섯 개는 같은 RDS PostgreSQL 서버를 쓰되 업무별 DB를 나눠 쓴다.

통합 Swagger는 브라우저에서 API 문서를 읽고 요청을 시험하는 화면이다. 서비스 목록에서 부품을 고르면 게이트웨이가 `/docs/item` 요청을 부품 서비스의 `/v3/api-docs`로 전달한다. **문서가 열리는지**와 **로그인한 직원이 부품을 조회할 수 있는지**는 서로 다른 경로로 확인한다.

[호스트 Nginx 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/cf49ea12b8e97a8f47c2972d26e4a441b240749c/deploy/nginx/cog-erp.conf) · [게이트웨이 경로와 필터](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/cf49ea12b8e97a8f47c2972d26e4a441b240749c/api-gateway/src/main/resources/application.yml) · [통합 Swagger 초기화](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/cf49ea12b8e97a8f47c2972d26e4a441b240749c/api-gateway/src/main/resources/static/swagger-ui/init.js) · [부품 API의 401과 403](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-auth-token)

### 그림에서 판매·구매 서비스의 화살표가 되돌아가는 이유

지점 직원이 판매 요청서에 품번 두 개를 넣으면, 판매 서비스가 두 품번을 모아 부품 서비스에 한 번에 조회한다. 직원이 로그인할 때 받은 토큰을 함께 보내므로 부품 서비스는 누구의 요청인지 확인할 수 있다. 판매 서비스는 조회 결과를 받은 뒤 요청서 작성을 이어간다.

실선의 부품 조회는 판매 코드에서 확인할 수 있는 호출이다. 점선은 구매 서비스에 열려 있는 알림 전달 경로다. 알림 서비스는 내부 발신 요청의 서비스 토큰과 권한을 확인한다. 서비스마다 접속할 수 있는 내부망이 다르므로, 게이트웨이에서 조회가 성공해도 판매 서비스에서 부품에 도달하는 경로는 따로 확인한다.

인증용 Redis는 인증 서비스의 두 버전이 같은 내부 주소로 접속할 수 있도록 구성돼 있다. 기존 인증 구조 문서에서 확인한 **갱신 토큰 해시**의 저장 위치는 PostgreSQL의 `refresh_token` 테이블이다. 갱신 토큰은 로그인 상태에서 새 접근 토큰을 받을 때 쓰인다.

[판매 서비스의 부품 조회 코드](https://github.com/Hyundai-Autoever-4th-ERP/erp-sales/blob/f3c4d46/src/main/java/erp/sales/client/item/HttpItemClient.java) · [서비스별 내부망과 슬롯](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/cf49ea12b8e97a8f47c2972d26e4a441b240749c/compose.blue-green.yaml) · [내부 주소와 인증 저장소 설명](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-architecture)

## 2. 팀원이 새 버전을 배포하면

**블루·그린 배포**는 기존 버전이 요청을 처리하는 동안 새 버전을 따로 띄우는 방식입니다. Jenkins가 배포할 이미지를 저장하고 EC2에 배포를 요청하면, EC2에서 새 버전을 실행합니다. 새 버전의 API가 정상 동작하는지 점검한 뒤 요청이 향하는 곳을 바꿉니다.

```mermaid
flowchart TD
    jenkins["Jenkins 공통 배포 파이프라인<br/>erpService.groovy"]
    jenkins -->|컨테이너 이미지 업로드| ecr[("이미지 저장소 · Amazon ECR")]
    jenkins -->|원격 배포 요청| ssm["AWS SSM<br/>deploy-dev.sh"]
    ssm -.->|EC2에서 실행| deploy["EC2 배포 스크립트<br/>deploy-service.sh"]
    deploy --> engine["블루·그린 배포 제어<br/>blue-green.py"]

    engine -->|새 버전 기동| gateway["API 게이트웨이 또는 배포 대상 서비스"]
    engine -->|기본 동작 점검| checks["API 점검 스크립트<br/>check-dev-api.sh"]
    engine -->|업무 서비스 경로 전환| router["내부 서비스 라우터"]
    engine -->|게이트웨이 경로 전환| nginx["개발 서버의 Nginx"]

    test["배포 자동 테스트<br/>test-blue-green.py"] -->|배포 동작 검증| engine
```

### 그림 속 스크립트가 배포 한 건을 처리하는 순서

예를 들어 부품의 블루가 요청을 받고 있다면 그린에 새 버전을 띄운다. 여기서 색은 두 실행 자리인 **슬롯**을 뜻한다.

| 시점 | 실제로 확인하는 것 |
| --- | --- |
| 빌드 후 | Jenkins 배포 스크립트가 이미지를 ECR에 올리고, 이미지 내용을 식별하는 값인 **다이제스트**를 얻는다. SSM은 이 값과 대상 서비스 이름을 개발 EC2에 전달한다. |
| 전환 전 | 배포 스크립트가 기존 슬롯의 공개 경로를 먼저 확인한다. 이어서 Docker Compose로 반대 슬롯을 띄우고, 요청한 이미지인지와 실제 API 응답을 검사한다. 이 단계에서는 기존 슬롯이 계속 요청을 받는다. |
| 전환할 때 | 부품처럼 **업무 서비스**를 배포하면 내부 Nginx의 해당 서비스 경로를 바꾼다. **게이트웨이**를 배포하면 호스트 Nginx가 바라보는 게이트웨이 포트를 바꾼다. 두 경우 모두 Nginx 설정 문법을 검사한 뒤 적용한다. |
| 전환 후 | 외부 응답 헤더에서 새 슬롯이 응답했는지 확인하고 API를 다시 호출한다. 부품 배포는 판매 서비스의 네트워크에서도 부품 목록을 조회한다. 게이트웨이 배포는 추가 Swagger 검증까지 통과해야 확정된다. |

예를 들어 부품 목록 검사는 HTTP 성공 여부와 응답 본문의 `data.content`가 목록인지까지 살핀다. 부품이 0개면 빈 목록도 정상이다. 새 슬롯의 직접 검사가 실패하면 그 버전으로 경로를 넘기지 않고, 전환 뒤 검사에서 실패하면 복구 절차가 기존 슬롯을 다시 가리키게 한다. `ci/test-blue-green.py`는 이 배포 로직을 시험하는 테스트 코드이고, 배포 도중 실행하는 API 검사는 `deploy/check-dev-api.sh`가 맡는다.

[Jenkins 공통 파이프라인](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/cf49ea12b8e97a8f47c2972d26e4a441b240749c/vars/erpService.groovy) · [ECR 업로드와 SSM 요청](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/cf49ea12b8e97a8f47c2972d26e4a441b240749c/resources/erp/deploy-dev.sh) · [EC2 배포 진입점](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/cf49ea12b8e97a8f47c2972d26e4a441b240749c/deploy/deploy-service.sh) · [슬롯 전환과 복구 코드](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/cf49ea12b8e97a8f47c2972d26e4a441b240749c/deploy/blue-green.py) · [API 검사](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/cf49ea12b8e97a8f47c2972d26e4a441b240749c/deploy/check-dev-api.sh) · [배포 로직 테스트](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/cf49ea12b8e97a8f47c2972d26e4a441b240749c/ci/test-blue-green.py)

## 증상에서 다음 문서 찾기

| 보이는 증상 | 먼저 확인할 곳 |
| --- | --- |
| Swagger 문서는 열리는데 부품 목록이 401 또는 403이다 | 로그인 토큰 검증과 부품 권한 확인 단계를 따라간다. [부품 API 인증과 권한](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-auth-token) |
| 판매 요청서를 작성할 때만 부품 조회가 실패한다 | 판매 서비스가 쓰는 내부 주소, 직원 토큰 전달, 응답 대기 시간을 확인한다. [RestClient 연동 예시](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-architecture#서비스-간-동기-http-호출은-restclient로) |
| 새 컨테이너는 켜졌지만 Jenkins에서 배포가 실패했다 | 후보 슬롯 직접 검사, 경로 전환, 전환 후 검사 중 어느 단계였는지 배포 로그에서 찾는다. [배포 판정과 복구 기록](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback) |
