# Jenkins는 왜 같은 Gradle 파일을 다시 받았을까?

부품 코드를 바꾸면 Jenkins가 빌드를 실행한다. 이때 쓰는 도구가 Gradle이다. 필요한 라이브러리를 내려받고, 코드를 컴파일하고 테스트해 실행 가능한 프로그램을 만든다.

빌드가 끝나면 Jenkins는 임시 작업 공간(빌드 컨테이너)과 테스트용 데이터베이스를 지운다. 덕분에 다음 테스트는 빈 DB에서 시작하지만, Gradle이 내려받은 파일도 임시 공간과 함께 사라졌다. 소스 한 줄만 바꿔 다시 빌드해도 지난번 다운로드를 재사용할 곳이 없었다.

다시 쓸 수 있는 다운로드 파일을 보관하는 곳을 **캐시**라고 한다. `main`과 `develop` 빌드에서는 Gradle의 저장 경로(`GRADLE_USER_HOME`)를 컨테이너가 사라져도 남는 저장 공간(Docker 볼륨)에 연결했다. 부품 서비스의 `develop` 빌드는 `gradle-erp-item-develop`을 다시 쓰고, 알림 서비스나 `main` 빌드는 각자의 볼륨을 쓴다.

모든 기능 브랜치에 볼륨을 만들면 브랜치가 늘 때마다 Jenkins 서버에 남는 볼륨도 늘어난다. 오래 쓰는 두 브랜치로 범위를 좁힌 이유다. 소스는 매번 해당 커밋에서 새로 꺼내고, 빌드 명령도 여전히 `clean build`다. [캐시를 추가한 코드 변경](https://github.com/Hyundai-Autoever-4th-ERP/infra/commit/8cff25f05ebaee136b547dc287293b2db72501c8)

## 다시 쓰는 것과 매번 검사하는 것

같은 커밋을 두 번 빌드해도 테스트는 매번 새로 실행한다. 특히 Auth와 재고는 빌드마다 새 데이터베이스에서 동작을 확인해야 하기 때문이다.

| 단계 | 두 번째 빌드에서 하는 일 | Jenkins 로그에서 볼 것 |
| --- | --- | --- |
| Gradle과 라이브러리 다운로드 | 볼륨에 남은 같은 버전의 파일을 사용한다. | 같은 파일을 다시 받았는지 확인한다. |
| 자바 코드 컴파일 | 입력이 같으면 저장한 결과물을 복원한다. | `compileJava FROM-CACHE` |
| 테스트 | 새로 만든 테스트 환경에서 실행한다. | `> Task :test`와 이번 빌드의 테스트 결과 |

[빌드 스크립트](https://github.com/Hyundai-Autoever-4th-ERP/infra/blob/main/resources/erp/db-build.sh#L74-L105)에서 작업 결과를 저장하는 Build Cache를 켜고 테스트는 매번 실행하도록 설정했다.

## 두 번째 빌드에서 무엇을 비교할까?

같은 Jenkins 에이전트에서 같은 `develop` 커밋을 두 번 빌드한다. 해당 브랜치에서 처음 내려받은 파일이 있다면 다음 실행에서도 같은 다운로드가 반복되는지 확인한다. Jenkins 에이전트에서 다음 명령으로 부품 서비스용 볼륨이 있는지도 살펴볼 수 있다.

```sh
docker volume inspect gradle-erp-item-develop
```

볼륨이 있어도 두 번째 빌드에서 다운로드가 반복된다면 두 실행의 브랜치와 볼륨 이름이 같은지 먼저 확인한다. 컴파일을 건너뛴 뒤 CPU 사용량이 어떻게 바뀌었는지는 [Auth·재고 동시 빌드 비교](https://github.com/Hyundai-Autoever-4th-ERP/infra/wiki/build-cache-benchmark)에 정리했다.
