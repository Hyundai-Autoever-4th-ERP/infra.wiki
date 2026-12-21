# Jenkins에서 개발 서버 배포가 멈췄을 때

**[Jenkins](https://cog-jenkins.duckdns.org/)에서 멈춘 빌드의 Console Output을 먼저 연다.** Jenkins가 결과를 기다리다 멈춘 뒤에도 개발 서버(EC2)는 배포를 계속할 수 있다. **기존 명령이 끝날 때까지 새 배포나 복구를 시작하지 않는다.**

Jenkins는 AWS Systems Manager(SSM)를 통해 서버에 명령을 보낸다. 팀원은 Jenkins에서 결과를 확인하고, 서버가 새 버전으로 전환하다 멈춘 경우에만 Jenkins에서 복구한다. 기존 명령을 찾기 어려울 때는 인프라 담당자가 AWS에서 이력을 확인한다.

## 1. 콘솔에서 마지막 배포 명령을 찾는다

서비스명, 빌드 번호, 배포할 커밋의 식별값(SHA), 실행 시각을 기록한다. `Submitted SSM command` 뒤에 붙은 값이 명령 ID다. 한 빌드에서 여러 번 보냈다면 **마지막 명령**의 결과를 확인한다.

| 콘솔에 보이는 내용 | 다음에 할 일 |
| --- | --- |
| 테스트나 이미지 빌드 단계에서 실패해 아직 배포 요청을 보내지 않았다 | 아직 서버에서 바뀐 것은 없다. 처음 실패한 단계의 로그를 확인한다. |
| `phase=dns` 또는 `DNS unavailable after switch` | [DNS 조회 실패 대응](#dns-조회가-실패하면)에 따라 실패한 위치를 확인한다. 두 슬롯이 남아 있다면 새 배포를 시작하지 않는다. |
| `Slot check …/15`에서 502가 보인다 | 같은 빌드의 검사와 복원 결과를 끝까지 읽는다. 첫 502만 보고 다시 빌드하지 않는다. |
| `Status unknown for SSM` 또는 `Polling ended before SSM` | Jenkins가 결과를 받지 못했다. 2단계에서 기존 명령을 조회한다. |
| `SSM returned no command ID` 또는 `SSM submission unconfirmed` | 요청이 서버에 도착했을 수 있다. 재실행을 멈추고 인프라 담당자에게 확인을 요청한다. |
| 명령이 끝났고 성공이나 실패 결과가 보인다 | 3단계에서 복구가 필요한지 판단한다. |

## 2. 결과가 안 보이면 기존 명령을 조회한다

### 업무 서비스의 `main` 자동 배포

Jenkins는 서버·서비스·커밋별로 배포 이력을 기록한다. 명령을 보낸 뒤 결과를 받지 못하면 이력에 `unconfirmed`(미확인)로 남긴다.

**명령 ID가 있고, 대상 서버와 현재 `main`의 SHA가 중단된 빌드와 같을 때만** 다음 순서로 조회한다.

1. 해당 서비스의 Jenkins `main`에서 `REDEPLOY_DEV`를 **해제**한 채 다시 빌드한다. 미확인 이력이 있으면 이 옵션을 켜도 Jenkins는 기존 명령만 조회한다.
2. `Checking existing SSM command … from build …`의 ID와 빌드 번호가 원래 기록과 같은지 확인한다.
3. 실행 중이면 기다린다. 조회가 다시 끊기면 SHA와 명령 ID가 그대로인지 확인한 뒤 같은 방법으로 조회한다. 결과가 나오면 3단계로 간다.

### 인프라 담당자에게 확인을 요청할 때

다음 중 하나라도 해당하면 **다시 빌드하지 않는다.** 담당자에게 빌드 링크와 번호, 서비스명, SHA, 실행 시각(KST)을 전달한다. 명령 ID가 보이면 함께 전달한다.

- 명령 ID가 없거나 배포 이력에 `-`로 남았다.
- 대상 서버나 `main`의 SHA가 바뀌었다.
- 조회한 명령 ID나 빌드 번호가 원래 기록과 다르다.
- 수동 배포나 복구 작업(`erp-dev-release`)의 결과를 알 수 없다.

담당자는 AWS Systems Manager의 **Run Command 이력**에서 원래 명령과 결과를 찾는다. ID를 모르면 대상 서버, 제출 시각, 서비스명과 배포 이미지의 식별값(digest)을 대조한다. 확인 전에는 배포 이력을 지우거나 새 명령을 보내지 않는다.

## 3. 명령이 끝나면 복구가 필요한지 판단한다

개발 서버에는 기존 버전과 새 버전을 실행할 자리가 하나씩 있다. 각 자리를 **슬롯**이라고 부른다.

| 확인한 결과 | 다음에 할 일 |
| --- | --- |
| 업무 서비스 배포 성공(`Success`, `deploy completed`, `reconcile completed`) | 공개 API와 응답 헤더에서 새 슬롯이 응답하는지 확인하고 마친다. |
| `Failed`, `Cancelled`, `TimedOut` | 처음 실패한 요청을 찾고 이전 슬롯으로 돌아갔는지 확인한다. 원인을 해결한 뒤 전환이 남아 있을 때만 4단계로 간다. |
| `Connections still draining` 또는 `Reconcile the outstanding blue-green deployment first` | 서버에 마치지 못한 전환이 남아 있다. 전환 중인 서비스의 명령이 끝났는지 확인한 뒤 4단계로 간다. |
| Gateway에서 `Gateway switched; awaiting Swagger verification` 뒤에 Jenkins가 멈췄다 | 첫 명령 성공 후에도 CORS와 Swagger 검사가 남는다. 이후 검증·복원 명령이 있다면 결과를 확인한다. 검증이 끝나지 않았으면 4단계로 간다. |

SSM이 반환한 **`TimedOut`은 명령의 실패가 확정된 상태**다. Jenkins에 `Polling ended before SSM`만 보인다면 명령 결과는 아직 모른다.

## 4. 전환이 남은 서비스만 Jenkins에서 복구한다

[erp-dev-release](https://cog-jenkins.duckdns.org/job/erp-dev-release/) → **Build with Parameters**에서 `SERVICE`를 고른다. `REVISION`은 비우고 복구 옵션 하나만 켠 뒤 **Build**를 누른다.

| 복구 대상 | `SERVICE` | `RECOVER_DOMAIN` | `RECHECK_GATEWAY` |
| --- | --- | --- | --- |
| 업무 서비스 | 중단된 서비스명(부품이면 `erp-item`) | 켬 | 끔 |
| Gateway | `api-gateway` | 끔 | 켬 |

Jenkins가 SSM의 `ERP-DeployServiceDev`에 `operation=pending`을 보낸다. 팀원이 AWS에서 같은 명령을 따로 실행할 필요는 없다. 서버는 중단된 단계에 따라 다음 작업을 결정한다.

- 공개 검사 중(`checking`)에 DNS 조회가 멈췄다면 새 슬롯과 이미지가 전환 기록과 같은지 확인한 뒤 공개 경로를 다시 검사한다. 통과하면 업무 서비스는 전환을 확정하고 Gateway는 다음 검증을 기다린다.
- 준비 중(`preparing`)이거나 복원 중(`restoring`)이면 이전 슬롯으로 되돌린다.
- 확정 중(`accepting`)이면 새 슬롯을 다시 검사하고 이전 슬롯 정리를 마친다.
- Gateway가 검증 대기 중(`pending`)이면 공개 경로를 다시 검사한다. 통과하면 Jenkins가 CORS와 Swagger 검증을 이어간다. `checking`과 `pending` 모두 DNS 조회가 계속 실패하면 두 슬롯을 유지한다. 그 밖의 공개 경로 검사 실패는 이전 슬롯으로 복원한다.

`Another service owns the transition`이 보이면 콘솔에 표시된 서비스의 빌드부터 확인한다. 개발 서버에서는 한 번에 한 서비스만 전환한다.

## 5. 공개 주소에서 결과를 확인한다

`No pending release`는 마치지 못한 전환이 없다는 뜻이다. 이전 슬롯으로 돌아간 뒤에도 이 문구가 나온다. 콘솔의 최종 결과를 [공개 API 응답과 슬롯 헤더](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback#어느-슬롯이-응답하는지-확인하기)와 대조한다.

이전 슬롯으로 돌아갔다면 실패 원인을 먼저 해결한다. 업무 서비스의 자동 배포가 실패로 확정됐고 **같은 SHA를 다시 배포해야 할 때만** 다음 `main` 빌드에서 `REDEPLOY_DEV`를 켠다.

## DNS 조회가 실패하면

`curl exit 6`, `EAI_AGAIN`, `ENOTFOUND`는 주소에 해당하는 IP를 찾지 못했다는 뜻이다. 이때는 서버가 요청을 받기 전이라 HTTP 상태 코드가 없다.

1. 실패한 위치와 시각을 먼저 기록한다. Jenkins에서는 CORS와 Swagger 로그를, 개발 EC2에서는 SSM 명령 출력을 확인한다.
2. 같은 환경에서 `dig +short cog-erp.duckdns.org A`로 주소를 조회하고 `curl -fsS https://cog-erp.duckdns.org/health/item`으로 HTTPS 응답을 확인한다. [개발 서버와 AWS 외부 감시 결과](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/grafana-prometheus#공개-경로의-응답-시간)도 같은 시각에 비교한다.
3. 주소 조회와 접속이 복구되고 기존 명령이 끝났다면 4단계에서 중단된 서비스를 선택한다. `REVISION`은 비우고 업무 서비스는 `RECOVER_DOMAIN`, Gateway는 `RECHECK_GATEWAY`만 켠다.

개발 서버는 DNS 조회가 실패한 공개 요청을 1초 간격으로 최대 3회 시도한다. 슬롯 확인은 전체 15회 안에서 DNS 실패가 3회 쌓이면 멈춘다. Jenkins는 DNS 오류가 난 CORS와 Swagger 검사를 0.5초, 1초 뒤에 다시 시도한다. 전환 뒤에도 주소를 찾지 못하면 새 슬롯이 요청을 받는 상태로 배포 확정을 보류한다. 두 슬롯이 남아 있는 동안 다른 서비스의 전환도 대기한다.

## 슬롯 검사에서 502가 보인다면

공개 주소로 보낸 GET 요청에 HTTP 200과 기대한 슬롯 헤더가 함께 와야 검사를 통과한다. 502·503·504, 일시적인 연결 오류나 시간 초과, 200이지만 헤더가 다르거나 없는 경우에는 1초 간격으로 첫 요청을 포함해 최대 15회 확인한다. 요청당 제한 시간은 5초다. 401·403 등 다른 HTTP 오류는 즉시 실패로 판정한다.

새 슬롯으로 전환한 직후 502 등으로 검사를 통과하지 못하면 서버가 이전 슬롯으로 되돌리고 공개 경로를 다시 검사한다. 복원 검사까지 실패했다면 마지막 URL과 HTTP 상태 코드, 예상 슬롯을 기록한다. 명령이 끝나고 원인을 해결한 뒤 4단계에서 복원을 마친다.

[도메인 복구 변경 #41](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/41) · [슬롯 검사 변경 및 검증 #43](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/43) · [배포 이력 변경 및 검증 #44](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/44)

[Jenkins 파라미터 정의](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/Jenkinsfile.dev) · [커밋별 이력 처리](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/resources/erp/deploy-dev-once.sh) · [SSM 요청과 결과 조회](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/resources/erp/deploy-dev.sh)
