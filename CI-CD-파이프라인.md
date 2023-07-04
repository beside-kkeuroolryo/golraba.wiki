# GitHub Actions CI

- main 브랜치에 대한 Pull Request 요청이 생성되거나 동기화, 재생성될 때마다 `src/**`, `build.gradle` 에 변경 사항이 있을 경우 아래에 정의한 워크플로우를 실행합니다.
- 워크플로우는 ubuntu 환경에서 실행됩니다.
- `actions/checkout@v3` 액션을 사용하여 레포를 체크아웃합니다.
- `actions/setup-java@v3` 액션을 사용하여 Java 17 을 설정합니다.
- `actions/cache@v3` 을 사용하여 Gradle 캐시를 사용합니다.
- `gradlew` 파일에 실행 권한을 부여합니다.
- Gradle 을 사용하여 테스트를 수행합니다.
- 테스트가
  - 정상적으로 수행되면 Merge 를 진행합니다.
  - 정상적으로 수행하지 않았다면 에러를 확인하고, 해결한 뒤 다시 CI 워크플로우를 통해 테스트합니다. 테스트가 정상적으로 수행되어야만 Merge 를 진행합니다.

# GitHub Actions CD

- main 브랜치에 push 할 때 `src/**`, `build.gradle` 에 변경 사항이 있을 경우 아래에 정의한 워크플로우를 실행합니다.
- 워크플로우는 ubuntu 환경에서 실행됩니다.
- `actions/checkout@v3` 액션을 사용하여 레포를 체크아웃합니다.
- `actions/setup-java@v3` 액션을 사용하여 Java 17 을 설정합니다.
- application-db.yml 파일에 환경변수로 지정한 DB 정보를 설정합니다.
- `actions/cache@v3` 을 사용하여 Gradle 캐시를 사용합니다.
- `./gradlew build` 명령어를 사용하면 Spring Boot 프로젝트를 빌드합니다.
- Dockerfile 을 사용하여 Docker image 를 빌드합니다.
  - 빌드된 image 를 Docker Hub 에 푸시합니다.
- SSH 를 통해 원격 서버에 연결합니다.
  - 원격 서버에서 실행 중인 Docker Container 가 있으면 중지, 삭제한 뒤 Docker Hub 에서 image 를 받아와서 image 를 실행합니다.