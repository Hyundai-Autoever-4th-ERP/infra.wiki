# Jenkins는 왜 같은 Gradle 파일을 다시 받았을까?

부품 코드를 바꾸면 Jenkins가 빌드를 실행한다. 이때 쓰는 도구가 Gradle이다. 필요한 라이브러리를 내려받고, 코드를 컴파일하고 테스트해 실행 가능한 프로그램을 만든다.

빌드가 끝나면 Jenkins는 임시 작업 공간(빌드 컨테이너)과 테스트용 데이터베이스를 지운다. 덕분에 다음 테스트는 빈 DB에서 시작하지만, Gradle이 내려받은 파일도 임시 공간과 함께 사라졌다. 소스 한 줄만 바꿔 다시 빌드해도 지난번 다운로드를 재사용할 곳이 없었다.

다시 쓸 수 있는 다운로드 파일을 보관하는 곳을 **캐시**라고 한다. `main`과 `develop` 빌드에서는 Gradle의 저장 경로(`GRADLE_USER_HOME`)를 컨테이너가 사라져도 남는 저장 공간(Docker 볼륨)에 연결했다. 부품 서비스의 `develop` 빌드는 `gradle-erp-item-develop`을 다시 쓰고, 알림 서비스나 `main` 빌드는 각자의 볼륨을 쓴다.

모든 기능 브랜치에 볼륨을 만들면 브랜치가 늘 때마다 Jenkins 서버에 남는 볼륨도 늘어난다. 오래 쓰는 두 브랜치로 범위를 좁힌 이유다. 소스는 매번 해당 커밋에서 새로 꺼내고, 빌드 명령도 여전히 `clean build`다. [캐시를 추가한 코드 변경](https://github.com/Hyundai-Autoever-4th-ERP/infra/commit/8cff25f05ebaee136b547dc287293b2db72501c8)

## 두 번째 빌드에서 무엇을 비교할까?

같은 Jenkins 에이전트에서 같은 `develop` 커밋을 두 번 빌드한다. 첫 실행에서는 Gradle 배포본과 의존성을 받는 로그를 보고, 두 번째 실행에서는 같은 파일을 다시 받는지 확인한다. Jenkins 에이전트에서 다음 명령으로 부품 서비스용 볼륨이 있는지도 살펴볼 수 있다.

```sh
docker volume inspect gradle-erp-item-develop
```

볼륨이 있다는 것만으로 다운로드 재사용을 확인할 수는 없다. 두 빌드의 다운로드 로그를 비교한다. 여기에서 다룬 것은 다운로드 캐시다. 이후 컴파일 결과까지 재사용하는 Gradle Build Cache를 적용한 실험은 [Auth·재고 동시 빌드 비교](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/build-cache-benchmark)에 정리했다.
