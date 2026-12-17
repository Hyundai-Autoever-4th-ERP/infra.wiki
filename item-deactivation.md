# 사용을 중단한 부품은 어디에서 보일까?

기존 요청서에서 품번을 찾아볼 때와 새 요청서에서 사용할 부품을 고를 때는 필요한 목록이 다르다. 이 프로젝트에서 사용 중단은 부품에 ‘더 이상 사용하지 않음’ 표시를 남기는 작업이다. 품번(SKU)으로 조회하면 그 부품의 상세 정보와 사용 상태를 계속 확인할 수 있다.

**사용 가능한 부품만 보여 주는 화면은 목록 요청에 `active=true`를 넣어야 한다.** 이 조건을 생략하면 중단한 품번도 검색 결과에 나온다. [목록 필터 구현](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/blob/1ddcb4dd8f64f47213404815a508626755aff697/src/main/java/erp/item/repository/ItemRepository.java#L18-L40)

아래 예시는 Item 서비스 통합 테스트에서 사용한 경로다. 통합 Swagger에서는 `/api/items`로 시작한다.

예를 들어 새 요청서에서 부품을 고르는 화면은 `GET /api/v1/items?active=true`로 조회한다. 기존 요청서에 적힌 품번을 확인할 때는 `GET /api/v1/items/{sku}`로 상세 정보를 읽는다.

## 같은 품번으로 확인하기

통합 테스트에서는 본사 관리자가 `PATCH /api/v1/items/{sku}`에 `{"active": false}`를 보내 사용을 중단한다. 그다음 지점 직원이 같은 품번을 조회하면 요청에 따라 결과가 달라진다.

| 조회 방법 | 중단한 품번 |
| --- | --- |
| 목록에서 `active=true` | 제외된다 |
| 목록에서 `active=false` | 검색 조건에 맞으면 나온다 |
| 목록에서 `active` 생략 | 검색 조건에 맞으면 나온다 |
| 상세 `GET /api/v1/items/{sku}` | HTTP 200, `data.active`는 `false` |

통합 테스트는 본사 관리자가 부품을 수정한 뒤 **같은 지점 직원**으로 상세와 활성 목록을 차례로 조회한다. 상세에는 변경된 단가와 사용 상태가 남고, 활성 목록에서는 그 품번이 빠지는지 확인한다. [부품 API 통합 테스트](https://github.com/Hyundai-Autoever-4th-ERP/erp-item/blob/1ddcb4dd8f64f47213404815a508626755aff697/src/test/java/erp/item/integration/ItemApiIntegrationTest.java#L53-L79)

개발 서버에서 중단품이 보이면 목록 요청의 `active` 조건과 해당 품번의 상세 응답을 대조한다. 두 조회만으로 검색 조건과 저장된 상태를 구분할 수 있다.

---

[위키 홈](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki) · [알림 중복 접수](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/notification-retry)
