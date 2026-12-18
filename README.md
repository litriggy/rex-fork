# rex-fork

지금 돌고 있는 Claude Code 세션을 Rex 터미널로 포크하는 Claude Code 스킬이에요.
포크는 지금 세션에 탭으로, 새 Rex 세션으로, 또는 한 세션에 탭 여러 개로 띄울 수 있어요. 원래 세션은 그대로 남아요.

A Claude Code skill that forks the running Claude Code session into Rex: as a tab in the current Rex session, as a new Rex session, or as several tabs at once. The original session is left untouched. (The skill's instructions are written in Korean.)

## 필요한 것 / Requirements

- Claude Code가 Rex 터미널 안에서 돌고 있어야 해요 (`REX_BLOCK`이 설정됨). Claude Code running inside a Rex terminal.
- `rex` CLI, `jq`, `claude`

## 설치 / Install

플러그인으로 / As a plugin:

```
/plugin marketplace add litriggy/rex-fork
/plugin install rex-fork@rex-fork
```

플러그인 스킬이라 `/rex-fork:rex-fork`로 불러요. Invoke it as `/rex-fork:rex-fork`.

개인 스킬로 / As a personal skill (`/rex-fork`):

```sh
mkdir -p ~/.claude/skills/rex-fork
curl -fsSL https://raw.githubusercontent.com/litriggy/rex-fork/main/skills/rex-fork/SKILL.md \
  -o ~/.claude/skills/rex-fork/SKILL.md
```

## 쓰는 법 / Usage

```
/rex-fork                       # 위치와 개수를 물어봐요 / asks where and how many
/rex-fork 탭                     # 지금 Rex 세션에 탭 하나 / one tab in this Rex session
/rex-fork 탭 2                   # 탭 두 개 / two tabs
/rex-fork 새 세션 3 auth-fork     # 새 Rex 세션에 탭 세 개 / new Rex session with three tabs
/rex-fork my-project            # 기존 세션 my-project에 탭 / a tab in existing session "my-project"
```

## 동작 / How it works

- 이 세션 ID(`${CLAUDE_SESSION_ID}`)와 세션 기록의 첫 `cwd`를 찾아 `claude --resume <ID> --fork-session`을 그 폴더에서 띄워요.
- `rex new` / `rex window new`에 `--interactive`를 붙여 `~/.zshrc`의 PATH를 읽어요.
- 띄운 뒤 `rex capture`로 각 탭 화면을 확인해요.
- 폴더 신뢰 확인 창은 대신 답하지 않아요. 홈 폴더에서는 포크마다 떠요.
- 스킬은 `/rex-fork`로 직접 부를 때만 실행돼요 (`disable-model-invocation: true`).

## License

MIT
