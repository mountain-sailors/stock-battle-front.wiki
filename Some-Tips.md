## git commit message template

커밋 메시지 템플릿을 설정해 커밋할 때마다 템플릿을 참고하여 규칙에 맞게 메시지를 작성할 수 있습니다.

### 설정 방법

> ref. https://junwoo45.github.io/2020-02-06-commit_template/
> 

#### 1. root 디렉토리에서 아래의 커맨드를 실행해 템플릿을 저장합니다.

```
# 현재 레포지토리에만 설정
git config commit.template .github/.gitmessage.txt

# 전역으로 설정
git config -g commit.template .github/.gitmessage.txt

```

#### 2. `git commit` 명령어로 저장한 커밋 템플릿을 확인할 수 있습니다.