# 현대파츠 ERP 인프라 개발 기록

개발 EC2는 팀 연동에 계속 쓰고, 시연 환경은 EKS로 분리하기로 했습니다. EKS 배포 설정은 현재 로컬에서 검증한 단계입니다.

## EKS 시연 준비

| 주제 | 글 |
| --- | --- |
| 시연 비용 | [워커만 끄면 시연 비용도 멈출까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/eks-cost) |
| 네트워크 | [워커는 한 대인데 왜 서브넷을 두 개 잡았을까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/eks-network) |
| Jenkins 배포 | [EKS에 부품을 배포하면 개발 EC2도 바뀔까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/eks-jenkins) |
| 서비스 연동 | [부품 Pod가 떴다. 로그인한 직원도 부품을 조회할 수 있을까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/eks-item-request) |

## 개발 EC2 운영

| 주제 | 글 |
| --- | --- |
| 개발 서버 · HTTPS | [개발 서버를 다시 켰는데 인증서 갱신은 왜 기다릴까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/certificate-renewal) |
| Jenkins · 빌드 | [Jenkins는 왜 같은 Gradle 파일을 다시 받았을까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gradle-cache) |
| 배포 · 복구 | [새 부품 서비스가 뜨지 않으면?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback) |

[팀 리허설 일정과 확인할 것](https://app.notion.com/p/4296da9ae26a806e9904f1999ff88a2d)
