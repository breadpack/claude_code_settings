## SourceGenerator

- SourceGenerator가 생성한 코드는 빌드 시 파일로 출력되지 않으므로 파일 검색을 통해 찾을 수 없다. 필요 시 사용자에게 코드 내용을 요청해야한다.

## Code Implementation Guidelines

- 새로운 코드를 구현하기 전에 기존 로직에 이미 구현되어 있는 기능이 있는지부터 검색해야한다.

## Code File Management

- 코드 파일의 크기가 500라인이 넘어가면 파일을 분리해야한다.
- 파일을 분리할 때는 다음의 기준으로 판단하여 분리한다:
  - SOLID 원칙에 따라 class 리팩토링을 통해 코드를 분리한다.
  - class, struct 별로 파일을 분리한다.
  - partial class를 사용하여 파일을 분리한다.

## Test Execution

- TUnit 테스트를 실행할 때는 반드시 `tunit-test-runner` 에이전트를 사용해야 한다.
- 직접 `dotnet test` 명령어를 실행하지 말고, Task 도구의 `subagent_type=tunit-test-runner`를 사용하여 테스트를 실행한다.
- 테스트 실행 요청 예시: "테스트 실행", "단위 테스트", "TUnit 테스트" 등