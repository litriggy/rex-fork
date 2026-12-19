# rex-fork 설치 가이드

[English](INSTALL.md) · **한국어**

## 1. 필요한 것

| 필요한 것 | 확인 방법 | 참고 |
|---|---|---|
| Rex | Rex 터미널에서 `echo $TERM_PROGRAM` → `rex` | Claude Code는 Rex 터미널 안에서 실행해야 해요. macOS 26.2의 Rex 1.0.1에서 확인했어요 |
| `rex` 명령 | Rex 터미널에서 `rex ls` | Rex 터미널에서는 Rex가 `rex`를 PATH에 넣어 줘요 |
| Claude Code | `claude --version` | 2.1.351–2.1.352에서 확인했어요 |
| `jq` | `jq --version` | 최근 macOS에는 `/usr/bin/jq`가 있어요. 없으면 `brew install jq` |

포크는 셸 설정 파일(zsh라면 `~/.zshrc`)을 읽는 새 셸에서 `claude`를 실행해요. 새 터미널에서 `claude`가 실행되면 거기서도 실행돼요.

## 2. 설치

하나만 고르세요. 둘 다 설치하면 `/rex-fork`와 `/rex-fork:rex-fork`가 함께 보여요.

### 플러그인으로: `/rex-fork:rex-fork`

Claude Code 안에서:

```
/plugin marketplace add litriggy/rex-fork
/plugin install rex-fork@rex-fork
```

터미널에서 해도 돼요:

```sh
claude plugin marketplace add litriggy/rex-fork
claude plugin install rex-fork@rex-fork
```

설치한 뒤 Claude Code를 다시 시작하세요. 플러그인 스킬은 플러그인 이름이 앞에 붙어서 `/rex-fork:rex-fork`로 불러요.

### 개인 스킬로: `/rex-fork`

```sh
mkdir -p ~/.claude/skills/rex-fork
curl -fsSL https://raw.githubusercontent.com/litriggy/rex-fork/main/skills/rex-fork/SKILL.md \
  -o ~/.claude/skills/rex-fork/SKILL.md
```

한 프로젝트에서만 쓰려면 `~/.claude/skills` 대신 그 프로젝트의 `.claude/skills/rex-fork/SKILL.md`에 두세요. 새 스킬은 보통 바로 잡히지만, 목록에 안 보이면 Claude Code를 다시 시작하세요.

## 3. 설치 확인

1. Rex 터미널에서 Claude Code를 시작해요.
2. `/rex-fork`(플러그인이면 `/rex-fork:rex-fork`)를 입력하면 명령 목록에 `[탭|새 세션|<세션 이름>] [개수] [라벨] [포크에 넘기기|멈춤]` 힌트와 함께 보여요. 탭, 새 세션, 세션 이름 가운데 하나를 쓰고, 그다음 개수, 라벨, 넘기기나 멈춤을 써요.
3. `/rex-fork 탭`을 실행해요. 지금 Rex 세션에 탭이 하나 생기고, 그 탭에 이 대화를 이어받은 Claude Code가 떠요. 화면은 지금 탭에 그대로 있어요.
4. 새 탭에 `Accessing workspace` 신뢰 확인 창이 뜨면 그 탭에서 직접 `Yes, I trust this folder`를 골라요. 홈 폴더처럼 신뢰가 기억되지 않는 폴더에서는 포크할 때마다 떠요.

권한 모드에 따라 Claude가 스킬의 Bash 스크립트를 실행하기 전에 승인을 물어요. 스크립트는 `rex`, `jq`, `find`, `grep`, `mktemp`를 쓰고, 이 세션의 기록 파일은 읽기만 해요.

## 4. 업데이트

- 플러그인: 아래를 실행한 뒤 Claude Code를 다시 시작해요.

  ```sh
  claude plugin marketplace update rex-fork
  claude plugin update rex-fork@rex-fork
  ```

- 개인 스킬: 2의 `curl` 명령을 다시 실행해요.

## 5. 삭제

- 플러그인:

  ```sh
  claude plugin uninstall rex-fork@rex-fork
  claude plugin marketplace remove rex-fork
  ```

- 개인 스킬: `rm -r ~/.claude/skills/rex-fork`

## 6. 문제 해결

| 증상 | 해결 |
|---|---|
| `/rex-fork`가 목록에 없어요 | 파일이 `~/.claude/skills/rex-fork/SKILL.md`에 있는지 보고 Claude Code를 다시 시작해요. 플러그인으로 설치했으면 `/rex-fork:rex-fork`로 찾아요. |
| `이 Claude는 Rex 터미널 안에서 돌고 있지 않음` | Claude Code가 Rex 밖(다른 터미널이나 IDE)에서 돌고 있어요. Rex 터미널에서 Claude Code를 시작하세요. |
| `rex: command not found` | Rex 터미널 밖이에요. Rex 터미널 안에서는 Rex가 `rex`를 PATH에 넣어 줘요. |
| 포크 탭이 열렸다가 바로 닫혀요 | 새 셸이 `claude`를 못 찾는 경우가 많아요. `rex new rex-fork-check --interactive --keep-open -- claude --version`을 실행하고, `rex-fork-check` 세션을 열어 출력을 본 뒤 `rex kill rex-fork-check`로 닫아요. |
| 포크마다 신뢰 확인 창이 떠요 | 홈 폴더처럼 신뢰가 기억되지 않는 폴더에서는 정상이에요. 프로젝트 폴더는 한 번만 물어요. |
| `세션 기록을 찾지 못함` | 세션 기록이 `~/.claude/projects`에 있어야 해요. `CLAUDE_CONFIG_DIR`을 쓴다면 그 아래 `projects`예요. |
| `jq: command not found` | `brew install jq` |
| 포크에 넘긴 작업이 시작되지 않아요 | 그 탭의 신뢰 확인 창에서 Yes를 골랐는지 봐요. 그래도 멈춰 있으면 그 탭에서 Enter를 누르거나 "하던 작업 이어서 해"라고 보내요. |
