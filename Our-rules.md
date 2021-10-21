## Workflow
- 작업 내용을 이슈에 등록합니다.
- 작업할 이슈에 대한 branch를 생성합니다. (아래 [Branch strategy](#branch-strategy) 참고)
- 작업이 끝나면 push하고 Pull Request를 작성합니다. PR을 작성할 땐 **꼭 체크리스트를 확인**해 작성합니다.
- 등록 후 리뷰어의 Approve를 받으면 Squash merge로 develop 브랜치에 merge합니다.

## Branch strategy
- 브랜치 전략은 기본적으로 git flow 를 따릅니다.
- 작업할 땐 develop 브랜치를 기준으로 새 브랜치를 만들어서 작업합니다.
- 브랜치 이름은 `feat/add-roompage` 처럼 타입과 기능 이름을 `/` 로 구분합니다.

## Commit convention
- 커밋 규칙은 [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/#summary)를 기반으로 작성합니다.
- ex) `feat: add login page`, `chore: install package`
- [git commit message template](https://github.com/mountain-sailors/stock-battle-front/wiki/Some-Tips#git-commit-message-template) 를 설정하면 헷갈리지 않고 컨벤션에 맞게 커밋 메시지를 작성할 수 있습니다.
