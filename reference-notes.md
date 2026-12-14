# 개발 서버 운영 문서 모음

개발 API와 빌드 도구 Jenkins는 각각 별도의 EC2(AWS 가상 서버)에서 실행된다. 접속할 때 인증서가 궁금하면 첫 번째 글을, 코드를 바꾼 뒤 빌드에서 같은 파일을 또 받는 이유가 궁금하면 두 번째 글을 보면 된다.

| 주제 | 글 |
| --- | --- |
| 개발 서버 · HTTPS | [개발 서버를 다시 켰는데 인증서 갱신은 왜 기다릴까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/certificate-renewal) |
| Jenkins · 빌드 | [Jenkins는 왜 같은 Gradle 파일을 다시 받았을까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gradle-cache) |
| 블루·그린 전환 | [후보 검사와 이전 슬롯 복원](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/service-rollback) |
| Jenkins 중단 | [SSM 명령 확인과 서비스별 복구](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/jenkins-deployment-recovery) |

[팀 인프라·배포 가이드](https://app.notion.com/p/4246da9ae26a8155865dc26bada91738)
