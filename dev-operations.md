# 개발 서버 디스크와 DB 복구

**배포가 멈췄다면 [Jenkins의 마지막 로그](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/jenkins-deployment-recovery)부터 확인한다.** 데이터가 사라졌다면 영향을 받는 작업을 멈추고 마지막 정상 시각과 최초 이상 시각을 한국 시간으로 기록한다. 같은 작업을 다시 실행하면 원인 파악과 복구가 더 어려워질 수 있다.

| 증상 | 먼저 확인할 곳 |
| --- | --- |
| 이미지 다운로드 전에 배포가 멈춘다 | [서버 자원](https://cog-monitor.duckdns.org/d/erp-infra)에서 개발 서버의 디스크 사용률과 남은 공간 |
| 로그인은 되는데 사용자 목록이 열리지 않는다 | [요청 추적](https://cog-monitor.duckdns.org/d/erp-logs)과 배포 로그의 관리자 조회 검사 결과 |
| 여러 서비스에서 DB 오류가 발생한다 | [RDS 상태](https://cog-monitor.duckdns.org/d/erp-db)에서 연결 수, 가용 메모리, 읽기·쓰기 지연 |
| API와 Grafana가 모두 열리지 않는다 | AWS 서울 리전의 EC2 실행 상태, 예약 종료 시각, CloudWatch 경보 |

## 디스크 부족으로 배포가 멈췄을 때

개발 EC2(`m7i-flex.large`)에서 이미지가 쌓이면서 루트 디스크 사용률이 86%까지 올랐다. 2026년 12월 16일에 연결된 EBS 볼륨을 12GiB에서 20GiB로 늘리고 운영체제가 새 공간을 쓸 수 있게 XFS 파일시스템도 확장했다. **확장 직후 사용률은 52%였다.** 인스턴스 수와 CPU 사양은 유지했다.

| 개발 서버 점검 시점 | 디스크 사용률 | 남은 공간 |
| --- | --- | --- |
| 확장 전 | 86% | 1.8GiB |
| 20GiB 확장 직후 | 52% | 9.7GiB |
| 수집기 설치와 미사용 이미지 31개 정리 후 | 48% | 약 11GiB |

첫 정리 직후 같은 조건으로 다시 조회했을 때 삭제 후보는 0개였다. 블루·그린 배포 후에도 디스크 사용률은 48%였다.

[디스크 경보](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/prometheus/alerts.yml)는 사용률이 80% 이상 90% 미만이면 경고, 90% 이상이면 위험으로 분류한다. 해당 상태가 2분 이상 이어지면 알린다. [배포 전 검사](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/deploy/images/list-old-images.py)는 Docker 저장 위치에 남은 공간이 **1,536MiB 미만**이거나 새 파일을 만들 수 있는 자리(inode)가 **10,000개 미만**이면 다운로드 전에 멈춘다. 경보와 배포 차단 기준이 다르므로 두 수치를 모두 확인한다.

개발 EC2에서 관리자 권한으로 아래 명령을 실행한다. 마지막 명령은 삭제 후보만 보여 준다.

```sh
cd /opt/erp
root=$(docker info --format '{{.DockerRootDir}}')
df -h "$root"
df -i "$root"
docker system df
systemctl list-timers erp-dev-image-cleanup.timer
journalctl -u erp-dev-image-cleanup.service -n 20 --no-pager
. ./registry.env
python3 ./list-old-images.py "$DEV_ECR_REGISTRY"
```

- [정리 타이머](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/deploy/images/erp-dev-image-cleanup.timer)는 부팅 5분 뒤부터 매시간 [정리 작업](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/deploy/images/erp-dev-image-cleanup.service)을 실행한다. 생성한 지 7일이 넘은 ERP 이미지 중 사용처가 없는 것만 대상으로 삼는다.
- 실행·중지 상태의 컨테이너, 블루·그린 양쪽 슬롯, 현재와 이전 복구 이미지가 참조하는 것은 보존한다. 배포 중이거나 완료하지 못한 전환이 있으면 정리를 보류한다. 보호할 이미지가 불명확하면 해당 서비스의 정리를 건너뛴다.
- 남은 공간이 2GiB 미만이면 로그 수집도 일시 중단된다. 정리 후에도 공간이 부족하면 어떤 디렉터리가 커졌는지 확인하고 볼륨 확장을 검토한다. 일괄 삭제로 복구용 이미지나 DB 볼륨을 지우지 않는다.

여유를 확보한 뒤 `python3 ./list-old-images.py "$DEV_ECR_REGISTRY" --check-space`를 실행한다. 통과하면 기존 배포의 완료 여부를 확인하고 [배포 복구 절차](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/jenkins-deployment-recovery)에 따라 재개한다.

## 로그인 성공 뒤에도 500이 발생할 때

사용자 목록 조회는 로그인과 다른 데이터를 읽는다. [배포 후 업무 검사](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/deploy/check-dev-api.sh)가 어느 단계까지 통과했는지 확인한다.

| 검사 | 확인하는 범위 |
| --- | --- |
| Auth 로그인과 `GET /api/users/me` | 로그인한 활성 계정의 정보와 일치하는지 확인한다. |
| 관리자 `GET /api/users?page=0&size=20` | 관리자 권한으로 사용자 목록 첫 페이지의 구조를 검사한다. |
| 부품과 알림 목록 | 목록 형태를 확인하고 결과가 있으면 부품 코드·이름·활성 여부와 알림 유형·요약·생성 시각을 검사한다. |

기존 검증 계정은 첫 로그인 시 비밀번호를 바꿔야 했다. 로그인에는 성공했지만 내 정보가 `403 PASSWORD_CHANGE_REQUIRED`로 거절됐다. [전용 계정을 사용하는 변경](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/65) 후 일반 직원으로 내 정보를, 관리자로 사용자 목록을 각각 확인한다.

개발 서버의 `/opt/erp/smoke-headers`에서 직원용 `auth-profile-login.json`과 관리자용 `auth-admin-login.json`을 읽는다. 두 파일은 root만 읽을 수 있다. Auth 또는 Gateway 배포 때 파일이 없거나 권한과 응답이 예상과 다르면 배포 검증이 실패한다. 팀에는 오류 시각, 응답 상태와 요청 ID만 전달하고 계정 파일은 공유하지 않는다.

## EC2나 RDS 경보를 받았을 때

개발 EC2가 멈추면 그 안의 Grafana도 열리지 않는다. 이때는 AWS 서울 리전의 EC2 상태와 [외부 감시](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/aws/external-watch.py)를 먼저 확인한다.

- **서버가 예정보다 일찍 꺼졌다.** 매분 AWS Lambda가 개발·Jenkins 서버를 각각 확인한다. 실제 기동을 확인한 서버가 중지되면 메일을 보낸다. 한국 시간 21시에 그날의 감시 상태를 초기화하므로 예정된 종료 때는 장애 알림을 보내지 않는다. 아침에 기동 자체가 없었던 경우에는 전날의 정상 종료와 구분할 수 없다.
- **EC2는 실행 중인데 화면이 안 열린다.** 기동 후 5분부터 ERP의 Swagger 화면과 Grafana·Jenkins의 로그인 화면을 확인한다. 인증서, HTTP 200, 화면별 본문 표시 중 하나라도 두 번 연속 실패하면 메일을 보낸다. 이후 성공하면 복구를 알린다.
- **감시 자체가 멈춘 것 같다.** 외부 점검 완료 신호가 5분간 없으면 [CloudWatch 경보](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/aws/aws-alarms.py) 중 `ERPDev-ExternalWatch`가 작동한다. Lambda 최근 실행 기록과 EventBridge 실행 일정을 확인한다. 외부 점검도 같은 SNS 메일 경로를 사용하므로 메일 전달 장애가 의심되면 SNS의 실패 건수도 확인한다.

| 조건 | 먼저 할 일 |
| --- | --- |
| 개발 또는 Jenkins EC2 상태 검사 5분 연속 실패 | EC2 콘솔에서 인스턴스와 기반 시스템 중 어느 검사가 실패했는지 확인한다. |
| EC2 CPU 5분 평균 90% 이상 | 같은 시간의 컨테이너 CPU, Jenkins 빌드와 배포 시점을 비교한다. |
| RDS 연결 70개 이상 또는 가용 메모리 80MiB 미만이 5분 지속 | 최근 배포로 두 슬롯이 함께 떠 있는지, 특정 서비스의 연결 수와 오래 열린 트랜잭션이 늘었는지 확인한다. |
| RDS CPU 90% 이상 또는 남은 공간 2GiB 미만이 5분 지속 | 같은 시각의 읽기·쓰기 지연과 대량 변경 작업을 확인한다. |

공유 RDS에서 확인한 `max_connections`는 **79개**다. 연결 수가 한도에 가까워지기 전에 조사할 시간을 확보하려고 경보 기준을 70개로 잡았다. 관리용 연결도 필요하므로 남은 자리를 서비스가 전부 쓸 수 있다고 가정하지 않는다.

[DB 유휴 연결을 60개에서 12개로 줄인 실험](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/db-pool-comparison)에서 서비스별 실측값, 배포 중 연결 상한과 지연 비교를 확인한다.

## 데이터 변경 전 백업과 사고 후 복구

**2026년 12월 16일 기준** 수동 스냅샷을 새 비공개 DB로 복원한 뒤 기존 서비스의 연결 주소를 그대로 둔 채 읽기 전용으로 확인했다. 재고 7개, 구매 3개, 알림 3개 테이블을 조회했고 재고 801건, 이동 이력 755건, 창고 85건을 읽었다. 검증용 DB는 삭제했고 수동 스냅샷은 보존했다.

**12월 17일 21시 24분(KST) 확인 결과, 개발 DB의 자동 백업 보존 기간은 1일이다.** 첫 암호화 자동 스냅샷이 21시 24분 31초에 완료됐다. RDS가 처음 표시한 복원 가능 시각은 21시 21분 59초였다. 그 이전 시점은 이번 자동 백업으로 복원할 수 없다.

| 12월 17일(KST) | 처리 결과 |
| --- | --- |
| 20시 10분 | 16일에 계획한 3일 보존 요청을 AWS가 무료 플랜 제한(`FreeTierRestrictionError`)으로 거절했다. |
| 20시 45분 | 보존 기간 0일, 자동 스냅샷과 최근 복원 가능 시각 모두 없음. `ERPDev-BackupStale` 경보가 발생한 상태였다. |
| 21시 20분 | 업무 서버를 중지한 상태에서 RDS에 1일 보존을 적용했다. |
| 21시 24분 | RDS 백업 상태가 `active`로 바뀌고 [외부 감시기](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/79)가 정상으로 판정했다. |
| 21시 25분 | CloudWatch의 `ERPDev-BackupStale` 경보가 `ALARM`에서 `OK`로 바뀌었다. |

[자동 백업을 켜거나 끌 때 DB 연결이 끊길 수 있다](https://docs.aws.amazon.com/ko_kr/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.BackupRetention.html). 작업 전에 팀과 시간을 조율한다.

### 스키마 변경 전

1. 서울 리전 RDS 콘솔에서 공유 개발 DB와 변경할 서비스·테이블을 대조한다. 대량 수정이나 테이블 삭제도 같은 절차를 따른다.
2. 수동 스냅샷을 만들고 변경 건, 기준 시각, 스냅샷 식별자를 기록한다. 상태가 `available`로 바뀐 뒤 변경한다.
3. 변경 후 대상 테이블의 행 수와 주요 데이터, 관련 API 응답을 확인한다. 자동 백업이 활성화됐는지는 보존 기간 **1일 이상**, 완료된 자동 스냅샷, **최근 복원 가능 시각**을 각각 확인한다.

### 손실이 의심될 때

1. 담당자와 추가 쓰기를 멈추고 잘못된 변경 직전 시각을 정한다. 현재 상태도 별도 스냅샷으로 보존한다.
2. 자동 백업의 복원 가능 범위 안이면 [특정 시점 복원](https://docs.aws.amazon.com/ko_kr/AmazonRDS/latest/UserGuide/USER_PIT.html)을 선택한다. 범위 밖이거나 자동 백업이 준비되지 않았으면 사고 전 [수동 스냅샷으로 복원](https://docs.aws.amazon.com/ko_kr/AmazonRDS/latest/UserGuide/USER_RestoreFromSnapshot.html)한다.
3. 복원 대상은 **새 임시 DB 인스턴스**다. 외부 공개를 끄고 VPC·서브넷과 보안 그룹을 확인한다. 공유 DB의 여러 서비스가 함께 복제되므로 기존 애플리케이션 연결 주소는 유지한다.
4. 임시 DB에서 읽기 전용으로 대상 테이블, 행 수와 주요 키를 대조한다. 도메인 담당자와 누락분과 사고 이후의 정상 변경분을 구별한 뒤 필요한 데이터만 복구한다.
5. 해당 API와 연관된 서비스까지 다시 확인한다. 복원 기준 시각, 실제 복구 범위와 소요 시간을 기록하고 검증이 끝난 임시 인스턴스를 정리한다.

### 자동 백업과 실제 복원 검증

[외부 백업 점검기](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/aws/external-watch.py)는 개발 EC2와 독립적으로 실행한다. 최초 판정 기준 시각은 2026년 12월 16일 20시 45분이다. 시각은 모두 한국 시간이다.

| [RDS 화면](https://cog-monitor.duckdns.org/d/erp-db)의 표시 | 해석과 다음 조치 |
| --- | --- |
| 적용 대기 | 첫 판정 시각 전이다. RDS에서 보존 기간을 먼저 확인한다. |
| 미검증 또는 측정 전 | DB가 중지 중이거나 재기동 후 백업 정보가 갱신되기 전일 수 있다. 백업이 켜져 있으면 최대 1시간 동안 스냅샷과 복원 시각 경보를 유예한다. 두 조건을 충족하면 유예를 끝낸다. 외부 감시 실행 시각과 마지막 실제 검사 시각을 따로 본다. |
| 정상 | 보존 기간 1일 이상, 완료한 자동 스냅샷 30시간 이내, 최신 복원 가능 시각 1시간 이내를 모두 만족한다. |
| 백업 기준 미달 또는 조회 오류 | RDS 이벤트, 스냅샷 완료 여부와 Lambda 오류를 확인한다. 검사를 건너뛴 동안에는 CloudWatch가 직전 경보 상태를 유지할 수 있다. |

[월간 복원 검증](https://github.com/Hyundai-Autoever-4th-ERP/infra/pull/68)은 **2027년 1월부터** 한 달에 한 번 실행한다. 10시부터 17시 전까지 개발 EC2가 SSM에 연결되고 공유 DB가 사용 가능하며 30시간 이내의 암호화된 자동 스냅샷이 있을 때 시작한다. 조건이 충족되지 않으면 다음 점검을 기다린다. 한 달 동안 조건이 맞지 않으면 해당 월 검증이 빠질 수 있다. 자동 백업이 꺼져 있으면 수동 스냅샷이 있어도 이 검증은 시작되지 않는다.

1. `erp-dev-restore-YYYYMM` 이름의 비공개 임시 DB에 복원한다. 원본 DB의 연결 주소와 서비스 설정은 유지한다.
2. 전용 SSM 명령이 복원 DB 식별자와 소유 태그를 확인한다. 6개 서비스의 DB에서 각 계정으로 읽을 수 있는 테이블 하나씩을 조회한다. 이 검사는 접근 가능 여부를 확인하며 전체 데이터 일치 여부는 별도 검증이 필요하다.
3. 성공하거나 실패하면 이번 실행이 만든 임시 DB를 삭제하고 실제 삭제를 확인한 뒤 결과를 알린다. 5분마다 진행 상태를 확인하며 별도 정리 일정도 15분마다 실행한다.
4. 실패 메일을 받으면 SSM의 `/erp/monitoring/restore-drill`에서 월과 단계, 명령 ID를 확인한다. 삭제가 지연되면 RDS 이벤트를 본다. 이름이 같아도 실행 ID와 소유 태그가 맞지 않으면 삭제를 보류한다.

## 사용료가 늘면

[예산 설정](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/monitoring/aws/cost-budget.py)은 AWS 계정 전체에서 크레딧을 빼기 전 월 사용료를 집계한다. 월 80달러 예산의 80%인 64달러와 100%인 80달러를 각각 **초과**하면 AWS Budgets가 이메일을 보낸다. 자동 중지는 없다. 기존 실청구 알림도 유지한다.

12월 1~15일 추정 사용료는 36.96달러였다. 같은 금액의 크레딧을 적용해 실청구액은 반올림하면 0달러였다. 알림이 오면 Cost Explorer에서 기간을 맞춘 뒤 서비스별로 묶어 사용료가 늘어난 항목을 찾는다.

**태그가 없는 이미지도 배포에 필요할 수 있다.** 12월 16일 ECR 7개 저장소의 이미지 60개를 확인했다. 무태그 2개는 태그가 있는 Gateway 이미지가 참조하는 실행 이미지와 빌드 증명 파일이었다. 둘 다 보존했다.

[정리 후보 조회](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/deploy/images/ecr-retention.py)는 최근 31일 동안 올리거나 가져온 이미지, 현재 배포, 양쪽 슬롯, 복구용 이미지, 서버 캐시와 다른 이미지의 참조를 확인한다. 보호 목록을 확정할 수 없으면 해당 서비스는 건너뛴다. 이 조회는 [개발 서버 디스크 자동 정리](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/deploy/images/list-old-images.py)와 별개이며 ECR에서 자동 삭제하지 않는다. [AWS의 이미지 삭제 동작](https://docs.aws.amazon.com/cli/latest/reference/ecr/batch-delete-image.html)상 식별자로 지우면 조회 이후에 추가된 태그도 함께 사라질 수 있다.

[Grafana와 Prometheus로 장애 찾기](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/grafana-prometheus) · [블루·그린 전환과 복구](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback)
