# Jenkins는 왜 같은 Gradle 파일을 다시 받았을까?

부품 서비스 빌드가 끝나면 Jenkins는 빌드 컨테이너와 테스트용 PostgreSQL을 지운다. 다음 빌드가 직전 테스트의 데이터에 영향을 받지 않게 하는 구조다. 그런데 내려받은 Gradle 파일도 컨테이너 안에 있었다. 소스 한 줄만 바꿔 다시 빌드해도 지난번 다운로드를 재사용할 곳이 없었다.

다음 빌드에 필요한 건 지난 테스트의 DB나 컴파일 결과가 아니라 Gradle이 이미 받아 둔 파일이었다. 그래서 `main`과 `develop` 빌드에서만 `GRADLE_USER_HOME`을 Docker 볼륨에 연결했다. 부품 서비스의 `develop` 빌드는 `gradle-erp-item-develop`을 다시 쓰고, 알림 서비스나 `main` 빌드는 각자의 볼륨을 쓴다.

모든 기능 브랜치에 볼륨을 만들면 브랜치가 늘 때마다 Jenkins 서버에 남는 볼륨도 늘어난다. 오래 쓰는 두 브랜치로 범위를 좁힌 이유다. 소스는 매번 해당 커밋에서 새로 꺼내고, 빌드 명령도 여전히 `clean build`다. [캐시 적용 전후 비교](https://github.com/Hyundai-Autoever-4th-ERP/infra/commit/8cff25f05ebaee136b547dc287293b2db72501c8)

## 두 번째 빌드에서 무엇을 비교할까?

같은 Jenkins 에이전트에서 같은 `develop` 커밋을 두 번 빌드한다. 첫 실행에서는 Gradle 배포본과 의존성을 받는 로그를 보고, 두 번째 실행에서는 같은 파일을 다시 받는지 확인한다. Jenkins 에이전트에서 다음 명령으로 부품 서비스용 볼륨이 있는지도 살펴볼 수 있다.

```sh
docker volume inspect gradle-erp-item-develop
```

**같은 파일을 다시 받은 이유는 빌드가 끝날 때 컨테이너와 함께 Gradle 다운로드 파일도 사라졌기 때문이다.** 수정 후에는 같은 에이전트에서 같은 서비스의 `develop`을 다시 빌드해 다운로드 로그를 비교하면 캐시 재사용 여부를 알 수 있다. 테스트 DB 준비와 `clean build`는 매번 수행한다. 전체 빌드 시간이 얼마나 줄었는지는 아직 측정하지 않았다.
