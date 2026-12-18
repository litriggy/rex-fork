---
name: rex-fork
description: 현재 Claude Code 세션을 Rex로 포크한다. 지금 세션의 탭, 새 Rex 세션, 또는 한 세션에 탭 여러 개로 띄운다. 작업 도중에 부르면 하던 작업을 이 세션이 이어서 하거나 포크에 넘긴다. /rex-fork로 직접 부를 때만 실행된다.
argument-hint: "[탭|새 세션|<세션 이름>] [개수] [라벨] [포크에 넘기기|멈춤]"
disable-model-invocation: true
---

이 세션의 대화를 이어받는 Claude Code 세션(포크)을 Rex에 띄운다. 지금 세션과 지금 탭은 그대로 둔다.

이 스킬은 사용자가 `/rex-fork`를 부를 때마다 한 번만 실행한다. 포크에서 이 기록을 이어받았거나 나중에 이 기록을 다시 읽을 때는 아래 스크립트를 다시 실행하지 않는다.

## 1. 정하기

사용자가 준 인자: `$ARGUMENTS`

정할 값은 넷이다.

- **위치**
  - 지금 세션에 탭: 이 Claude가 돌고 있는 Rex 세션에 탭으로 추가한다.
  - 새 Rex 세션: 새 세션을 만들어 거기에 띄운다.
  - 다른 기존 세션에 탭: 이미 있는 세션에 탭으로 추가한다. 포크를 한 세션에 모아 둘 때 쓴다.
- **개수**: 같은 지점에서 한 번에 띄울 포크 수. 기본 1이다. 2 이상이면 탭 이름 뒤에 `-1`, `-2` …가 붙는다.
- **라벨**: 탭 이름이다. 새 세션을 만들 때는 세션 이름으로도 쓴다. 주어지지 않으면 지금 작업을 나타내는 짧은 kebab-case 이름에 `-fork`를 붙인다 (예: `rex-skill-fork`).
- **하던 작업**: 끝나지 않은 작업이 있을 때만 정한다. 어느 한쪽만 이어서 한다. 두 세션이 같은 폴더에서 같은 작업을 하면 서로의 변경을 덮어쓴다.
  - 이 세션에서 계속 (기본): 포크는 대화만 이어받고 입력을 기다린다. 이 세션이 하던 작업을 이어서 한다.
  - 포크에 넘기기: 첫 포크가 남은 작업을 받아 바로 시작한다. 이 세션은 알린 뒤 그 작업을 멈춘다.
  - 멈춤: 어느 쪽도 이어서 하지 않는다.

끝나지 않은 작업이 있다는 것은 다음 가운데 하나다. 작업을 마쳤거나 사용자의 답을 기다리던 중이었으면 하던 작업은 없다.

- 앞의 요청을 처리하는 도중에 이 스킬이 들어왔다.
- 사용자가 작업을 중단(Esc)한 바로 뒤에 이 스킬을 불렀다.
- 앞의 답에서 하겠다고 한 단계가 남았거나, 기다리던 백그라운드 작업이나 에이전트가 아직 돌고 있다.

인자에서 네 값을 읽는다. 예: `탭`, `탭 2`, `새 세션`, `새 세션 3 auth-fork`, `my-project`, `탭 포크에 넘기기`.
`넘겨`, `포크가 이어서`도 포크에 넘기기로 읽고, `멈춤`, `이어서 하지 마`는 멈춤으로 읽는다.
세션 이름은 `rex ls`의 LABEL 열과 맞춰 본다. `My Project`처럼 공백이 들어갈 수 있다.

인자에 위치가 없으면 AskUserQuestion 한 번으로 묻는다. 인자로 이미 정해진 값은 넣지 않고, 하던 작업 질문은 하던 작업이 있을 때만 넣는다. 예를 들어 `/rex-fork 2`이면 위치만 묻는다(하던 작업이 있으면 그것도). 위치가 주어지면 묻지 않고, 정해지지 않은 값은 기본값으로 한다: 개수는 1개, 하던 작업은 이 세션에서 계속.

- 위치: `지금 세션에 탭` / `새 Rex 세션` / `다른 기존 세션에 탭`
- 개수: `1개` / `2개` / `3개` / `4개`
- 하던 작업: `이 세션에서 계속` / `포크에 넘기기` / `멈춤`

`다른 기존 세션에 탭`을 고르면 어느 세션인지 한 번 더 묻는다. 보기는 지금 세션을 뺀 `rex ls`의 세션 가운데 최대 4개로 하고, 직접 입력한 세션 이름도 받는다.

남은 작업이 이 세션에서 돌고 있는 백그라운드 작업이나 에이전트, 대기 중인 권한 승인에 걸려 있으면 포크에 넘기지 않는다. 이것들은 포크로 넘어가지 않으므로 이 세션에서 계속하고, 그 이유를 사용자에게 알린다.

## 2. 실행

Bash로 아래를 한 번에 실행한다. `WHERE`, `COUNT`, `NAME`과 넘길 내용만 채우고 나머지는 고치지 않는다.

- `WHERE`: 지금 세션에 탭이면 빈 값으로 둔다. 다른 기존 세션이면 그 세션의 라벨이나 ID를 넣는다. 새 세션이면 `rex ls`에 없는 라벨을 넣는다. 같은 라벨이 있으면 `-2`, `-3`을 붙인다. 있는 라벨을 그대로 넣으면 새 세션 대신 그 세션에 탭이 추가된다.
- `COUNT`: 개수.
- `NAME`: 탭 이름(라벨).
- 넘길 내용: 포크에 넘기기일 때만 `cat > "$HF" <<'REX_FORK_HANDOFF'` 줄과 `REX_FORK_HANDOFF` 줄 사이에 쓴다. 아니면 그 사이를 비워 둔다. 비어 있으면 포크는 대화만 이어받고 입력을 기다린다. 넘길 내용은 첫 포크만 받고, 나머지 포크는 입력을 기다린다.

```sh
WHERE=''
COUNT=1
NAME='<라벨>'
HF=$(mktemp "${TMPDIR:-/tmp}/rex-fork.XXXXXX") || exit 1
cat > "$HF" <<'REX_FORK_HANDOFF'
REX_FORK_HANDOFF
HANDOFF=$(cat "$HF"); rm -f "$HF"
SID='${CLAUDE_SESSION_ID}'
case "$SID" in ????????-????-????-????-????????????) ;; *) SID="$CLAUDE_CODE_SESSION_ID" ;; esac
case "$COUNT" in ''|*[!0-9]*|0) echo "COUNT는 1 이상의 정수여야 함: $COUNT" >&2; exit 1 ;; esac
T=$(find "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/projects" -maxdepth 2 -name "$SID.jsonl" -print 2>/dev/null | head -n 1)
[ -n "$T" ] || { echo "세션 기록을 찾지 못함: $SID" >&2; exit 1; }
DIR=$(grep -m 1 -o '"cwd":"[^"]*"' "$T" | cut -d '"' -f 4)
[ -d "$DIR" ] || { echo "시작 폴더를 찾지 못함: $DIR" >&2; exit 1; }
i=1; BLOCKS=''
if [ -z "$WHERE" ]; then
  [ -n "$REX_BLOCK" ] || { echo "이 Claude는 Rex 터미널 안에서 돌고 있지 않음" >&2; exit 1; }
  S=$(rex session inspect --json | jq -er '.session_id') || exit 1
  echo "지금 세션에 탭 추가: $S"
elif S=$(rex session inspect "$WHERE" --json 2>/dev/null | jq -er '.session_id'); then
  echo "기존 세션에 탭 추가: $WHERE ($S)"
else
  TAB=$NAME; [ "$COUNT" -gt 1 ] && TAB="$NAME-1"
  OUT=$(rex new "$WHERE" --window "$TAB" -c "$DIR" --interactive --json -- claude --resume "$SID" --fork-session ${HANDOFF:+"$HANDOFF"}) || exit 1
  S=$(printf '%s' "$OUT" | jq -er '.session_id') || exit 1
  B=$(printf '%s' "$OUT" | jq -er '.initial_windows[0].block_ids[0]') || exit 1
  echo "새 세션 만듦: $WHERE ($S)"
  echo "탭 $TAB: window=$(printf '%s' "$OUT" | jq -r '.initial_windows[0].window_id') block=$B"
  BLOCKS=$B; i=2
fi
while [ "$i" -le "$COUNT" ]; do
  TAB=$NAME; [ "$COUNT" -gt 1 ] && TAB="$NAME-$i"
  P=''; [ "$i" -eq 1 ] && P=$HANDOFF
  OUT=$(rex window new -s "$S" "$TAB" -c "$DIR" --interactive --focus=false --json -- claude --resume "$SID" --fork-session ${P:+"$P"}) || exit 1
  B=$(printf '%s' "$OUT" | jq -er '.block_ids[0]') || exit 1
  echo "탭 $TAB: window=$(printf '%s' "$OUT" | jq -r '.window_id') block=$B"
  BLOCKS="$BLOCKS $B"; i=$((i + 1))
done
echo "시작 폴더: $DIR / 원본 세션: $SID"
[ -n "$HANDOFF" ] && echo "넘긴 작업: 첫 포크가 받음"
sleep 5
for B in $(printf '%s' "$BLOCKS"); do echo "=== $B"; rex capture -s "$S" -b "$B" --trim | tail -n 8; done
```

넘길 내용은 아래 틀로 쓴다. 첫 줄은 그대로 둔다. 대화 기록은 포크에 다 넘어가니 길게 쓰지 않아도 되지만, 남은 것은 구체적으로 쓴다. `REX_FORK_HANDOFF`만 있는 줄은 넣지 않는다.

```text
너는 /rex-fork로 띄운 포크다. /rex-fork는 이미 끝났으니 다시 실행하지 않는다. 원래 세션은 아래 작업을 멈췄고, 이제 이 작업은 네가 맡는다.
요청: <사용자가 맡긴 일. 사용자의 말에 가깝게>
끝난 것: <한 일과 결과. 바꾼 파일, 돌린 명령>
남은 것: <다음에 할 일을 순서대로. 중단된 도구 호출이 있었으면 그 결과부터 확인한다>
남은 것부터 바로 이어서 한다.
```

`SID` 줄의 값은 Claude Code가 스킬을 불러올 때 이 세션 ID로 바꿔 넣은 것이다. UUID가 아니면 스크립트가 Bash 환경의 `CLAUDE_CODE_SESSION_ID`를 대신 쓴다.

## 3. 확인하고 알리기

capture 결과를 탭마다 본다.

- Claude Code 화면(이어받은 대화나 입력창)이 보이면 성공이다.
- `Accessing workspace` 신뢰 확인 창이 보여도 정상이다. 홈 폴더처럼 신뢰가 세션 단위로만 유지되는 폴더에서는 탭마다 뜬다. 대신 답하지 말고(`rex send-key` 금지), 사용자가 각 탭에서 `Yes, I trust this folder`를 고르게 한다.
- 화면이 비어 있으면 몇 초 뒤 그 블록만 `rex capture -s <세션 ID> -b <블록 ID> --trim`으로 다시 본다.
- 블록을 찾지 못하면 그 포크가 바로 끝난 것이다. 원인을 보려면 디버그용 새 세션 하나에 `--keep-open`을 붙여 띄운다: `rex new rex-fork-debug -c <시작 폴더> --interactive --keep-open --json -- claude --resume <원본 세션 ID> --fork-session`. capture로 오류를 읽고, 그 디버그 세션만 JSON에 나온 전체 세션 ID로 `rex kill` 한다.
- 포크에 넘겼으면 첫 포크에서 작업이 시작됐는지도 본다. 신뢰 확인 창이 떠 있으면 사용자가 Yes를 고른 뒤에 시작된다. 그 뒤에도 시작되지 않았으면 둘 중 하나다.
  - 입력창에 넘긴 내용만 들어가 있으면 사용자가 그 탭에서 Enter를 누르게 한다.
  - 입력창이 비어 있으면 넘길 내용이 전달되지 않은 것이다. 사용자가 그 탭에 "위 /rex-fork Bash 호출에 적힌 넘길 내용대로 이어서 해"라고 보내게 한다. 그 Bash 호출은 포크가 이어받은 기록에 들어 있다.

닫거나 지우는 것은 이번 실행이 만든 것만이다. 새로 만든 세션은 `rex kill <전체 세션 ID>`로, 새로 만든 탭은 `rex window close -s <세션 ID> <window:로 시작하는 전체 창 ID>`로 닫는다. 지금 세션이나 원래 있던 세션은 `rex kill` 하지 않는다.

사용자에게 알린다.

- 어디에 띄웠는지: 세션 라벨과 ID(`rex ls`에 나오는 끝 6자리), 탭 이름, 시작 폴더.
- 하던 작업이 있었으면: 어느 쪽이 맡는지.
- 새 세션이면: `rex new`는 Rex 앱 화면을 바꾸지 않으니 앱의 세션 목록에서 고르면 된다.
- 탭이면: 화면은 지금 탭에 그대로 있으니 탭 이름을 보고 옮겨 가면 된다.

## 4. 하던 작업으로 돌아가기

하던 작업이 있었을 때만 한다.

- 이 세션에서 계속: 3의 알림은 두세 줄로 하고, 같은 답 안에서 멈춘 곳부터 이어서 한다. 중단된 도구 호출이 있었으면 그 결과가 반영됐는지부터 확인한다.
- 포크에 넘기기: 알린 뒤 멈춘다. 사용자가 다시 시키기 전에는 이 세션에서 그 작업을 하지 않는다.
- 멈춤: 알리고 끝낸다.

## 참고

- 포크는 신뢰 확인 창을 넘긴 시점(창이 뜨지 않으면 띄운 시점)까지 기록된 대화를 가져간다. 그래서 `/rex-fork` 뒤에 나눈 대화나, 이 세션에서 계속한 작업의 일부도 들어갈 수 있다.
- 실행 중인 백그라운드 에이전트와 대기 중인 권한 승인은 넘어가지 않는다.
- 넘길 내용은 `claude`의 마지막 인자로 들어간다. Rex는 인자를 셸로 다시 해석하지 않고 그대로 넘기므로 따옴표, `$`, 백틱, 줄바꿈이 들어가도 된다.
- `--interactive`를 빼지 않는다. `claude`가 `~/.zshrc`에서만 PATH에 들어가는 경우(예: `~/.local/bin`)가 많아서, 빼면 `claude`를 찾지 못할 수 있다.
- 시작 폴더는 지금 `pwd`가 아니라 세션 기록의 첫 `cwd`다. `claude --resume`은 시작 폴더를 기준으로 기록을 찾는다.
- `rex capture`처럼 블록을 고르는 명령은 `-s`가 없으면 지금 Rex 세션 안에서만 찾는다.
- 이미 띄운 포크를 다른 세션의 탭으로 옮기려면 `rex window move -s <포크가 있는 세션> <창 ID> --to <옮길 세션>`을 쓴다.
