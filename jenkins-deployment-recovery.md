# Jenkins 개발 서버 배포가 끊겼을 때

먼저 중단된 빌드의 **Console Output**을 열어 서비스명, 커밋 SHA, 빌드 번호와 마지막 메시지를 확인한다. Jenkins가 멈춘 시점에도 EC2에서는 배포가 진행 중일 수 있다. 다음 표에서 마지막 메시지에 맞는 절차를 선택한다.

| 마지막으로 보인 메시지나 상황 | 팀원이 할 일 |
| --- | --- |
| `Slot check …/15`와 함께 502가 표시됨 | 같은 빌드에서 자동 재시도와 최종 슬롯 판정을 기다린다. |
| `Status unknown for SSM` 또는 `Polling ended before SSM` | 아래 **기존 명령 결과 확인** 절차를 따른다. |
| 명령이 종료됐지만 슬롯 확정 또는 복원 도중에 중단됨 | 아래 **중단된 슬롯 복구** 절차를 따른다. |
| Gateway 배포가 Swagger 검증을 기다리다가 중단됨 | 아래 Gateway 전용 설정으로 검증을 재개한다. |

## 1. 중단된 슬롯 복구

EC2는 어느 서비스가 어떤 슬롯으로 전환 중인지와 마지막 단계를 기록한다. 해당 배포 명령이 끝났는지 확인한 후 Jenkins에서 **erp-dev-release → Build with Parameters**를 연다.

| 복구할 대상 | SERVICE | RECOVER_DOMAIN | RECHECK_GATEWAY | REVISION |
| --- | --- | --- | --- | --- |
| 업무 서비스 | 중단된 서비스명(예: `erp-item`) | 체크 | 해제 | 비움 |
| Gateway | `api-gateway` | 해제 | 체크 | 비움 |

도메인 복구는 준비 중(`preparing`)이거나 복원 중(`restoring`)이면 이전 슬롯으로 되돌리고, 확정 중(`accepting`)이면 새 슬롯 확정을 마무리한다. Gateway는 검증 대기 중인 후보가 있으면 공개 경로를 확인하고 Swagger 검증을 이어간다. 다른 서비스가 전환을 소유한다는 메시지가 나오면 콘솔에 표시된 서비스의 빌드부터 확인한다.

복구 후에는 콘솔의 복원·확정 로그와 공개 API 응답, 응답 헤더의 슬롯을 함께 확인한다. `No pending release`는 남은 전환이 없다는 뜻이다. 이 문구만으로 새 버전이 활성화됐는지는 알 수 없다. 이전 슬롯으로 복원됐다면 실패 원인을 해결한 뒤 필요한 릴리스를 다시 배포한다. [도메인 복구 변경 #41](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/41) · [Jenkins 파라미터 정의](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/Jenkinsfile.dev)

## 2. 슬롯 전환 직후 502가 보일 때

스크립트는 공개 주소로 GET을 보내 HTTP 200과 기대한 슬롯 헤더가 함께 올 때까지 확인한다. 502·503·504, 일시적인 연결 실패·타임아웃, 200이지만 슬롯 헤더가 아직 맞지 않는 경우에는 시도 사이에 1초씩 기다린다. 첫 호출을 포함해 최대 15회이며, 각 호출의 제한 시간은 5초다. 401·403 등 다른 HTTP 오류는 즉시 실패로 판정한다.

후보 슬롯이 끝까지 검사를 통과하지 못하면 스크립트가 이전 슬롯으로 경로를 되돌리고 공개 경로를 다시 검증한다. 팀원은 첫 502에서 새 빌드를 누르지 말고 마지막 로그를 확인한다. 복원 검증까지 실패하면 마지막 URL·응답 코드·예상 슬롯을 기록하고, 원인을 해소한 뒤 1번 절차로 복원을 마무리한다. [슬롯 검사 변경 및 검증 #43](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/43)

## 3. 기존 명령 결과 확인과 중복 배포 방지

도메인 서비스의 자동 배포는 서비스·대상 인스턴스·main 커밋별로 이력을 관리한다. SSM 상태 조회가 끊기거나 Jenkins의 대기 시간이 끝나면 이력은 `unconfirmed`(미확인)로 남는다. **SSM이 반환한 `TimedOut`은 확정 실패**이므로 Jenkins의 조회 시간 만료와 구분한다.

1. 중단된 도메인의 Jenkins **main** 빌드에서 SHA와 `Submitted SSM command`의 명령 ID를 확인한다. 현재 main이 같은 SHA인지 확인한 뒤 같은 잡을 **REDEPLOY_DEV 해제** 상태로 다시 실행한다. main이 이미 바뀌었다면 원래 빌드 번호와 ID를 인프라 담당자에게 전달해 기존 명령을 조회한다.
2. 콘솔에서 `Checking existing SSM command … from build …`가 원래 ID·빌드 번호를 가리키는지 확인한다. 미확인 이력이 있으면 강제 재배포를 체크해도 기존 명령부터 조회하며 새 배포 명령을 보내지 않는다.
3. `Success`면 기존 명령으로 배포가 끝난 것이다. 공개 API와 슬롯을 확인하고 종료한다. 아직 실행 중이면 결과를 기다린다. 조회가 다시 끊기면 같은 ID로 1~2단계를 반복한다.
4. `Failed`, `Cancelled`, `TimedOut`이면 원래 명령의 출력을 읽고 슬롯 복구가 필요한지 확인한다. 원인 조치 후 **같은 SHA를 실제로 다시 배포할 필요가 있을 때만** 다음 빌드에서 `REDEPLOY_DEV`를 체크한다.
5. `SSM submission unconfirmed … reconcile the command ID`가 나오면 명령 제출 응답을 저장하지 못한 상태다. 재실행을 멈추고 서비스명·SHA·빌드 번호·시각을 인프라 담당자에게 전달한다. 담당자는 AWS Systems Manager의 Run Command 이력에서 대상 인스턴스, 시각, 서비스와 이미지 다이제스트를 대조해 실제 명령을 식별한다. 확인 전에는 배포 이력을 지우거나 수동 배포를 시작하지 않는다.

이 절차에서 조회하는 것은 Jenkins가 보낸 **SSM 명령의 결과**다. 1번의 수동 잡은 EC2에 남은 **슬롯 전환 기록**을 복구한다. 상태 조회가 끊겼다면 기존 명령 확인을 먼저 해야 한다. [배포 이력 변경 및 검증 #44](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/44) · [커밋별 이력 처리](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/resources/erp/deploy-dev-once.sh)
