# rex-fork

지금 돌고 있는 Claude Code 세션을 Rex 터미널로 포크하는 Claude Code 스킬이에요.
포크는 지금 세션에 탭으로, 새 Rex 세션으로, 또는 한 세션에 탭 여러 개로 띄울 수 있어요. 작업 도중에 부르면 하던 작업을 이 세션이 이어서 하거나 포크에 넘길 수 있어요.

A Claude Code skill that forks the running Claude Code session into Rex: as a tab in the current Rex session, as a new Rex session, or as several tabs at once. Called mid-task, it lets either this session or the fork carry on with the work. (The skill's instructions are written in Korean.)

## 설치 / Install

설치 방법, 설치 확인, 업데이트, 삭제, 문제 해결은 [INSTALL.md](INSTALL.md)에 있어요. See [INSTALL.md](INSTALL.md) for the full guide.

빠른 설치 / Quick install, as a plugin:

```
/plugin marketplace add litriggy/rex-fork
/plugin install rex-fork@rex-fork
```

플러그인 스킬이라 `/rex-fork:rex-fork`로 불러요. 개인 스킬로 설치하면 `/rex-fork`예요.
Invoke it as `/rex-fork:rex-fork` when installed as a plugin, or `/rex-fork` as a personal skill.

## 필요한 것 / Requirements

- Claude Code가 Rex 터미널 안에서 돌고 있어야 해요. Claude Code running inside a Rex terminal.
- `rex` CLI, `jq`, `claude`

## 쓰는 법 / Usage

```
/rex-fork                       # 위치와 개수를 물어봐요 / asks where and how many
/rex-fork 탭                     # 지금 Rex 세션에 탭 하나 / one tab in this Rex session
/rex-fork 탭 2                   # 탭 두 개 / two tabs
/rex-fork 새 세션 3 auth-fork     # 새 Rex 세션에 탭 세 개 / new Rex session with three tabs
/rex-fork my-project            # 기존 세션 my-project에 탭 / a tab in existing session "my-project"
/rex-fork 탭 포크에 넘기기          # 하던 작업을 포크가 넘겨받아요 / the fork takes over the work in progress
/rex-fork 탭 멈춤                 # 하던 작업을 아무도 이어서 하지 않아요 / nobody carries on
```

### 작업 도중에 부르면 / When called mid-task

| 하던 작업 / Work in progress | 동작 / What happens |
|---|---|
| 이 세션에서 계속 (기본) / this session (default) | 포크는 대화만 이어받고 기다리고, 이 세션이 멈춘 곳부터 이어서 해요. / The fork waits for input; this session resumes where it stopped. |
| 포크에 넘기기 / hand off | 첫 포크가 요청, 끝난 것, 남은 것을 정리한 메모를 받아 바로 시작하고, 이 세션은 멈춰요. / The first fork gets a handoff note and starts; this session stops. |
| 멈춤 / stop | 어느 쪽도 이어서 하지 않아요. / Neither carries on. |

어느 한쪽만 이어서 해요. 두 세션이 같은 폴더에서 같은 작업을 하면 서로의 변경을 덮어쓰니까요. 남은 작업이 이 세션의 백그라운드 작업이나 에이전트에 걸려 있으면 포크에 넘기지 않고 이 세션에서 계속해요.

Only one side carries on, because two sessions doing the same work in one folder overwrite each other's changes. Work that depends on this session's background tasks or agents stays here.

## 동작 / How it works

- 이 세션 ID(`${CLAUDE_SESSION_ID}`)와 세션 기록의 첫 `cwd`를 찾아 `claude --resume <ID> --fork-session`을 그 폴더에서 띄워요.
- 포크에 넘길 때는 메모를 첫 포크의 프롬프트로 줘요: `claude --resume <ID> --fork-session "<메모>"`. Rex는 인자를 셸로 다시 해석하지 않고 그대로 넘겨요.
- `rex new` / `rex window new`에 `--interactive`를 붙여 `~/.zshrc`의 PATH를 읽어요.
- 띄운 뒤 `rex capture`로 각 탭 화면을 확인해요.
- 폴더 신뢰 확인 창은 대신 답하지 않아요. 홈 폴더에서는 포크마다 떠요.
- 스킬은 `/rex-fork`로 직접 부를 때만 실행돼요 (`disable-model-invocation: true`).

## 알려진 제약 / Known limitations

- 포크는 대화 기록만 이어받아요. 돌고 있는 백그라운드 에이전트와 기다리던 권한 승인은 넘어가지 않아요. / Only the conversation carries over, not running background agents or pending approvals.
- 포크는 신뢰 확인 창을 넘긴 시점까지의 대화를 가져가요. / A fork loads the conversation as of the moment its trust prompt is accepted.
- 넘긴 메모가 신뢰 확인 뒤 자동으로 전송되는지는 아직 확인하지 못했어요. 안 되면 그 탭에서 Enter를 누르거나 이어서 하라고 보내세요. / Not yet confirmed that the handoff note is sent automatically after the trust prompt. If it isn't, press Enter or tell that tab to carry on.
- 작업 중에 `/rex-fork`를 입력하면 바로 실행되는지, 지금 턴이 끝난 뒤 실행되는지 확인하지 못했어요. 바로 포크하려면 Esc로 멈춘 뒤 부르세요. / Not confirmed whether `/rex-fork` typed mid-task runs at once or after the current turn. To fork right away, press Esc first.

확인한 환경 / Tested with: macOS 26.2, Rex 1.0.1, Claude Code 2.1.351–2.1.352.

## License

MIT
