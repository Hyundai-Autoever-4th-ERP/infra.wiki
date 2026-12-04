# 부품·알림 배포가 실패하면 어디부터 볼까?

**빈 목록은 정상이다.** 개발 서버에서 부품이나 알림 목록을 요청했을 때 HTTP 200이고 `data.content`가 배열이면 목록 검사를 통과한다. 새 직원에게 아직 알림이 없어도 같은 기준을 쓴다. [목록 응답 검사](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/758b35a797d18ed4e65cb0dee7c869d55938715c/deploy/check-dev-api.sh#L97-L117)

## 새 이미지가 배포 버전으로 기록되는 시점

```mermaid
flowchart TD
    swap["대상 컨테이너 교체"] --> check{"기동·헬스·API 검사 통과?"}
    check -->|예| accept["새 이미지 기록 · 빌드 성공"]
    check -->|아니요| prior{"직전 이미지가 있나?"}
    prior -->|예| restore["복구 후 헬스 재검사"]
    prior -->|아니요| stop["새 컨테이너 중지"]
    restore --> fail["이번 빌드는 실패"]
    stop --> fail
```

헬스체크가 통과하면 Gateway를 통해 OpenAPI 문서에 목록 GET 경로가 있는지 확인한다. 이어 서비스별 인증 헤더를 사용하고, 헤더 파일이 없으면 Auth에 로그인해 토큰을 받는다. 부품은 `/api/v1/items`, 알림은 `/api/v1/notifications`에 `size=1`로 요청한다. 여기까지 통과하면 새 이미지를 `deployed.env`에 기록한다. [검사 순서와 요청 경로](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/758b35a797d18ed4e65cb0dee7c869d55938715c/deploy/check-dev-api.sh#L41-L99)

## Jenkins 로그에서 처음 볼 줄

| 로그에 나온 문구 | 먼저 확인할 곳 |
| --- | --- |
| `configure a documented smoke request` | 배포된 OpenAPI 문서에 해당 GET 경로가 있는지 |
| `auth: login returned 401` | Auth 로그인에 쓰는 검증 계정의 사번과 비밀번호 |
| 목록 `GET`이 401 또는 403 | 해당 요청에 보낸 토큰의 유효성(401), 계정의 조회 권한(403) |
| `expected a list at data.content` | 응답에서 `content`가 `data` 아래 배열인지 |

`Rollback health UP`은 **직전 이미지로 돌아간 컨테이너가 헬스체크를 통과했다**는 뜻이다. 복구 단계에서는 목록 API를 다시 호출하지 않는다. 복구 후 실제 조회까지 확인하려면 같은 목록 요청을 다시 보낸다. [이미지 교체와 복구 처리](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/758b35a797d18ed4e65cb0dee7c869d55938715c/deploy/deploy-service.sh#L218-L233)

---

[위키 홈](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki) · [부품 사용 중단](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/item-deactivation) · [알림 중복 접수](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/notification-retry)
