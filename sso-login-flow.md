# 로그인은 한 번인데 인증 서버는 왜 세 대일까?

아침에 회사 포털에 로그인했다. 이어서 발주와 재고를 관리하는 업무 시스템(ERP)을 열었더니 비밀번호를 다시 묻지 않는다. 그사이 처음 로그인을 처리한 서버가 꺼졌다면 ERP는 여전히 나를 알아볼 수 있을까?

인증 개발자와 멘토링을 하면서 웹 서버, 클러스터, Redis 복제 이야기를 들었다. 서버 이름을 한 줄씩 적어 놓고 보니 **로그인 버튼을 한 번 누르면 이 서버를 전부 거치는지**부터 궁금했다.

> 아래 서버 대수와 배치는 질문을 풀기 위한 예시다. 현대파츠에서 실제로 사용한 구성과 시험 결과는 해당 기록에 연결했다.

## 포털에서 로그인했는데 ERP는 어떻게 알까?

여러 서비스가 한 번의 본인 확인 결과를 믿고 로그인을 처리하는 방식을 **통합 인증**(SSO)이라고 한다. 직원이 포털에 로그인한 뒤 처음으로 ERP를 여는 상황을 따라가 보자.

1. ERP에는 아직 이 직원의 로그인 기록이 없다. ERP가 브라우저를 통해 통합 인증 서비스에 본인 확인을 요청한다.
2. 인증 서비스는 브라우저가 보관했다가 보내는 작은 식별표(쿠키)로 앞서 로그인한 기록을 찾는다. 로그인 상태가 유효하고 추가 인증이 필요 없으면 직원에게 비밀번호를 다시 묻지 않는다.
3. ERP는 인증 서비스가 보낸 결과가 유효한지 확인하고 자체 로그인 상태를 만든다. 이 직원이 **발주를 승인할 수 있는지**는 ERP의 권한 규칙으로 판단한다.

로그인 후 여러 요청에 걸쳐 이어지는 상태를 **세션**이라고 한다. 포털, 인증 서비스, ERP가 각자 세션을 관리하면 통합 인증 서비스에서 로그아웃해도 ERP 세션은 남을 수 있다. 퇴사 처리 때는 기존 로그인까지 언제 끊기는지 확인해야 한다. [서비스별 세션의 만료와 재인증](https://pages.nist.gov/800-63-4/sp800-63b.html#sessionreauthn)

**실제 업무 시스템은 통합 인증에 어떻게 연결할까?** 현대오토에버는 [협력사 탄소 배출 이력 관리 시스템](https://www.hyundai-autoever.com/kor/about/pr/news/view.do?detailsKey=4461&monthQ=&q=&yearQ=)을 AWS에 구축하고 그룹 통합 인증(HMG SSO)을 위해 사내 데이터센터(IDC)와 전용선으로 연결했다. 아래에서는 가상의 로그인 서비스를 그려 요청 한 건이 어디로 가는지 살펴본다.

## Apache 두 대와 WAS 세 대를 모두 거칠까?

직원이 처음 비밀번호를 입력한 시점으로 돌아가 보자. 브라우저가 서버에 로그인을 처리해 달라고 보내는 메시지가 **요청**이고, 서버가 돌려주는 처리 결과가 **응답**이다. 아래 굵은 선이 이번 요청 한 건이 지나간 길이다. 가는 선은 다른 요청이 갈 수 있는 경로다.

```mermaid
flowchart TD
    user["직원 브라우저"] ==> lb["로드밸런서"]
    lb ==> web1["Apache 1"]
    lb --> web2["Apache 2"]
    web1 --> app1["인증 WAS 1"]
    web1 ==> app2["인증 WAS 2"]
    web1 --> app3["인증 WAS 3"]
    web2 --> app1
    web2 --> app2
    web2 --> app3
```

- **로드밸런서**(LB)가 요청을 받을 웹 서버를 고른다. 이번에는 Apache 1이다.
- **Apache HTTP Server**는 웹 서버다. 여기서는 앞에서 로그인 요청을 받아 뒤쪽의 인증 서버 한 대에 전달한다. 현대파츠에서 외부 Nginx가 요청을 받아 주는 모습을 떠올리면 된다. [Apache의 요청 전달과 분산](https://httpd.apache.org/docs/2.4/howto/reverse_proxy.html)
- **웹 애플리케이션 서버**(WAS)에서는 로그인 프로그램이 실행된다. 예를 들어 Spring Boot로 만든 같은 인증 프로그램을 세 곳에 띄워 두면 그중 2번이 이번 로그인을 처리한다.

같은 일을 할 서버 여러 대를 한 묶음으로 운영하면 **클러스터**가 된다. 요청이 늘 때 서버를 더 붙이는 것을 **스케일 아웃**이라고 한다. 장애에도 대비하려면 서로 다른 장비에 배치하고, 고장 난 장비를 감지해 새 요청을 다른 곳으로 보내야 한다.

**왜 웹 서버는 두 대고 인증 서버는 세 대일까?** 정해진 비율은 없다. 예를 들어 인증 서버 한 대가 멈춰도 남은 두 대가 출근 시간의 로그인을 감당해야 한다면 평소 세 대를 둔다. 웹 서버는 한 대로도 그 시간대의 요청을 모두 받을 수 있다고 하자. 이 경우 두 대를 준비하면 한 대가 멈춰도 된다.

### 다음 요청이 WAS 3으로 가면 로그인이 풀릴까?

WAS 2의 메모리에만 로그인 기록이 있고 WAS 3은 그 기록을 읽을 수 없다고 하자. 직원이 같은 쿠키를 보내도 WAS 3은 누구인지 확인하지 못한다. 세 서버가 로그인 기록을 한곳에 모아 두면 WAS 3도 그 기록을 읽을 수 있다. 이때 자주 쓰는 저장소가 데이터를 메모리에 두고 빠르게 읽는 **Redis**다. [Spring Session에서 Redis로 세션 공유하기](https://docs.spring.io/spring-session/reference/guides/boot-redis.html)

그런데 이번에는 **세 대가 다 같은 Redis를 본다. Redis가 멈추면 어떻게 될까?**

## Redis 복제와 DB 분리는 각각 무슨 문제를 풀까?

현대파츠에서는 로그인한 직원이 요청을 보낼 때마다 권한을 확인할 수 있도록 서버가 **액세스 토큰**을 발급한다. 화면은 이 토큰을 부품 조회 요청에 붙인다. 요청을 담당 서비스에 전달하는 Gateway는 토큰을 검사한 뒤 Redis에 해당 사번의 정지 표시가 있는지 확인한다. 위의 세션 공유 예시와 Redis에 보관하는 정보가 다르다.

[로컬 시험에서 Redis를 멈췄을 때](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/gateway-redis-health) Gateway 두 곳 모두 상태 점검에는 `UP`이라고 답했다. 유효한 토큰으로 부품 조회를 요청하자 두 곳 모두 `503 AUTH_UNAVAILABLE`을 반환했다. 정상 직원도 정지 여부를 확인할 수 없었기 때문이다.

계정이나 재고처럼 계속 보관할 정보를 모아 둔 곳이 **데이터베이스**(DB)다. 멘토링에서 들은 ‘나눈다’와 ‘복사한다’는 말을 현대파츠의 예로 풀어 보자.

| 궁금했던 말 | 무엇을 나누거나 복사하나? | 남는 질문 |
| --- | --- | --- |
| Redis 주 서버와 복제본(Master·Replica) | 주 서버가 받은 변경을 복제본이 따라 기록한다. 예전 문서의 Slave가 복제본이다. | 주 서버가 멈추면 누가 복제본을 새 주 서버로 정할까? |
| 업무별 DB 분리 | 현대파츠는 한 PostgreSQL 서버 안에 인증·부품 등 여섯 서비스의 DB를 따로 뒀다. | 그 서버 자체가 꺼지면 여섯 DB에 어떤 영향이 있을까? |
| DB 읽기 분산 | 조회 일부를 읽기 가능한 복제본으로 보낸다. | 방금 정지한 직원의 상태까지 복제됐을까? |

Redis에서는 **Sentinel** 같은 감시 프로그램이 장애를 판단하고 복제본을 새 주 서버로 올릴 수 있다. 기본 복제는 주 서버가 응답한 뒤에도 복제본이 변경을 따라가는 **비동기** 방식이다. 전환에 성공해도 직전 변경이 남았는지는 별개로 확인해야 한다. [Redis 복제](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/) · [Sentinel의 자동 전환](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/) · [PostgreSQL 복제와 대기 서버](https://www.postgresql.org/docs/current/high-availability.html)

**DB를 여섯 개로 나눠 두면 서버 한 대가 멈춰도 나머지 업무는 계속할 수 있을까?** 현대파츠처럼 한 서버 안에서 업무별로 DB를 나누면 부품 서비스가 인증 쪽 데이터에 접근하지 못하도록 권한을 나눠 줄 수 있다. 그래도 그 서버가 멈추면 여섯 DB 모두 접속이 끊긴다. 서버 장애까지 대비하려면 다른 장비에 복제본을 준비하고 장애 때 그쪽으로 연결을 바꿀 방법도 정해야 한다. [한 PostgreSQL 서버가 관리하는 여러 DB](https://www.postgresql.org/docs/current/creating-cluster.html)

읽기 요청을 복제본으로 보낼 때도 주의할 점이 있다. 복제가 늦으면 방금 정지한 직원이 잠시 정상으로 보일 수 있다. 그래서 정지 여부를 조회할 때는 복제본이 최근 변경까지 반영했는지 확인해야 한다.

## 현대파츠도 Blue와 Green이 있으니 이중화된 걸까?

[블루·그린 배포](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/infrastructure-walkthrough)에서는 Blue가 요청을 받는 동안 Green에 새 버전을 띄워 검사한다. 검사가 끝나면 Nginx가 새 요청을 Green으로 넘긴다. 두 버전을 띄울 자리가 같은 가상 서버(EC2)에 있어서 **EC2가 멈추면 두 자리 모두 쓸 수 없다.**

장애에 대비해 같은 역할을 두 곳에 준비하면 이중화, 세 곳에 준비하면 삼중화라고 부른다. 서버 한 대가 꺼져도 서비스를 계속 제공하는 것이 목표라면 어느 전원과 네트워크를 공유하는지, 남은 서버가 부하를 감당할 수 있는지까지 살펴야 한다. 이런 목표를 **고가용성**(HA)이라고 한다.

## GitLab으로 배포한다면 이 그림의 어디에 들어갈까?

직원이 로그인하는 동안에는 GitLab을 거칠 일이 없다. 개발자가 로그인 코드를 수정했을 때 GitLab이 등장한다. **GitLab**은 팀이 코드를 보관하고 서로의 변경을 검토하는 곳이다. 테스트와 배포를 자동으로 실행하는 GitLab CI/CD도 여기에 들어 있다.

수정한 코드를 실행할 수 있게 만드는 작업이 **빌드**다. 팀원이 코드를 자주 합치면서 빌드와 테스트를 자동으로 돌려 문제를 확인하는 과정을 **CI**, 통과한 버전을 배포할 수 있게 준비하거나 실제로 배포하는 과정을 **CD**라고 한다. 이 작업들을 실행 순서와 조건으로 묶은 것이 **파이프라인**이다.

예를 들어 로그인 오류를 고쳤다면 [GitLab 파이프라인](https://docs.gitlab.com/ci/pipelines/)을 이렇게 구성할 수 있다.

1. 개발자가 자기 작업 공간인 브랜치에 수정한 코드를 올리고, 팀원에게 검토와 병합을 요청한다. 이 요청이 **MR**이다.
2. 명령을 실행하는 프로그램인 **Runner**가 로그인 테스트를 돌린다. 실패하면 개발자가 고쳐서 다시 올린다.
3. 검토와 테스트를 통과하면 수정 내용을 팀의 기본 브랜치에 합친다. 그 버전을 빌드하고 테스트한 뒤 개발 서버에 배포한다.
4. 개발 서버에서 테스트 계정으로 로그인이 되는지 확인한다. 운영 서버 배포는 담당자가 승인한 뒤에만 실행하도록 정할 수도 있다.

| 개발자가 하는 일 | 현대파츠에서 한 방식 | GitLab을 쓴다면 |
| --- | --- | --- |
| 변경을 검토해 달라고 요청한다 | GitHub에서 Pull Request(PR)를 연다. | GitLab에서 Merge Request(MR)를 연다. |
| 실행할 작업을 정한다 | 각 서비스의 `Jenkinsfile`에서 [공통 배포 절차](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/vars/erpService.groovy)를 불러온다. | 저장소의 `.gitlab-ci.yml`에 작업과 조건을 적는다. |
| 실제로 명령을 실행한다 | Jenkins가 지정한 작업 환경(Agent)에서 실행한다. | 작업을 받아 실행하는 프로그램인 Runner가 실행한다. |

**현대파츠에서는 왜 Jenkins를 썼을까?** 여섯 서비스의 배포 이력을 한 화면에서 확인하고, 빌드와 배포 순서도 한곳에서 관리하고 싶었다. 예를 들어 부품과 알림은 저장소가 달라도 같은 배포 절차를 불러온다. [GitHub Actions에서도 여러 저장소가 같은 절차를 재사용할 수 있다.](https://docs.github.com/en/actions/concepts/workflows-and-actions/reusing-workflow-configurations) 우리 팀은 [Jenkins에서 개발 서버까지 이어지는 배포와 복구 절차](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/infrastructure-walkthrough)를 함께 관리했다.

<details>
<summary>GitLab에서 로그인 코드를 검토할 때 테스트만 돌리려면?</summary>

Java 21과 Gradle로 만든 예제다. 컨테이너를 실행할 수 있는 Runner와 실행 권한이 있는 `gradlew`가 준비돼 있다고 가정했다.

```yaml
login-test:
  image: eclipse-temurin:21-jdk
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
  script:
    - ./gradlew test
```

수정한 코드를 MR에 올리면 Runner가 테스트를 실행한다. 이 설정에는 서버를 교체하는 작업이 없다. 배포는 별도 작업으로 정의하고 사람이 실행 버튼을 눌러야 시작하게 만들 수도 있다.

[GitLab 파이프라인과 Runner](https://docs.gitlab.com/ci/) · [MR에서 실행하는 조건](https://docs.gitlab.com/ci/pipelines/merge_request_pipelines/) · [수동 배포 작업](https://docs.gitlab.com/ci/jobs/job_control/)

</details>

웹 서버도 두 대, 인증 서버도 세 대를 준비했다. 그림을 다시 보면 맨 앞에서 웹 서버를 고르는 장비는 여전히 한 대다. 그 장비가 꺼지면 직원은 어디로 접속할까?

---

[위키 홈](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki) · **다음 글** · [로드밸런서가 꺼지면 같은 주소를 어떻게 계속 쓸까?](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/load-balancer-failover)
