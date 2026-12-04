# EKS에 부품을 배포하면 개발 EC2도 바뀔까?

프론트 팀이 연동에 쓰는 곳은 개발 EC2다. 시연용 부품 이미지를 시험할 때마다 이 서버까지 바뀌면, 팀원이 호출한 API가 어느 버전인지부터 다시 확인해야 한다. 그래서 각 서비스에 배포 스크립트를 하나씩 추가하는 대신, 공통 Jenkins 파이프라인에서 이번 빌드의 목적지를 고르도록 했다.

| 도메인 Job의 선택 | main 빌드가 성공하면 |
| --- | --- |
| `AUTO` (기본값) | 기존 설정대로 개발 EC2의 해당 컨테이너를 교체한다. 개발 인스턴스가 지정돼 있을 때만 실행한다. |
| `EKS` | 시연 클러스터의 해당 Deployment에 새 이미지 digest를 지정한다. |
| `BUILD_ONLY` | 테스트와 빌드에서 끝낸다. |

예를 들어 부품 Job에서 `EKS`를 고르면 배포 스크립트는 kubeconfig가 서울의 `erp-demo` 클러스터를 가리키는지, namespace도 `erp-demo`인지 먼저 확인한다. 그다음 `erp-item` 이미지만 교체하고 rollout 결과를 기다린다. Gateway Job의 기본 동작은 빌드와 헬스체크다.

이 분기는 현재 로컬 파이프라인에 작성돼 있다. D-7에는 개발 EC2에서 실행 중인 부품 이미지 버전을 기록한 뒤 Jenkins에서 EKS 배포를 한 번 실행한다. 시연 Deployment의 digest만 바뀌었는지 양쪽을 대조해야 배포 대상 분리를 확인할 수 있다.

## Jenkins가 성공했다고 하면 어디까지 성공한 걸까?

Jenkins는 빌드 이미지를 ECR에 올린 뒤 digest를 조회하고, 선택한 Deployment의 이미지 주소에 그 digest를 넣는다. 같은 태그를 나중에 다른 빌드가 사용해도 이번에 배포한 내용을 식별할 수 있다. 그 뒤 최대 180초 동안 rollout 결과를 기다린다.

리허설에서는 부품 배포 전후에 다음 명령으로 시연 환경이 가리키는 이미지를 기록한다.

```sh
kubectl --context erp-demo -n erp-demo get deployment erp-item   -o jsonpath='{.spec.template.spec.containers[*].image}{"\n"}'
```

배포 도중 `Forbidden`이 나오면 Jenkins가 쓰는 IAM 역할의 EKS Access Entry와 해당 그룹에 연결한 namespace 권한을 확인한다.

**설계대로라면 EKS에 부품을 배포해도 개발 EC2의 부품 버전은 그대로다.** 실제로 분리됐다고 판단하려면 리허설에서 두 값을 대조해야 한다. EKS Deployment는 Jenkins가 방금 발행한 digest를 가리키고, 개발 EC2는 배포 전에 기록한 이미지를 계속 실행해야 한다. 이 글에서 확인한 범위는 로컬 파이프라인 설정까지다.
