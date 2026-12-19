# Installing rex-fork

**English** · [한국어](INSTALL.ko.md)

## 1. Requirements

| What | Check | Notes |
|---|---|---|
| Rex | `echo $TERM_PROGRAM` in a Rex terminal prints `rex` | Start Claude Code inside a Rex terminal. Tested with Rex 1.0.1 on macOS 26.2 |
| `rex` command | `rex ls` in a Rex terminal | Rex puts `rex` on the `PATH` of its terminals |
| Claude Code | `claude --version` | Tested with 2.1.351–2.1.352 |
| `jq` | `jq --version` | Recent macOS has `/usr/bin/jq`; otherwise `brew install jq` |

A fork starts `claude` in a new shell that reads your shell's startup files (`~/.zshrc` for zsh), so if `claude` runs in a new terminal, it runs there too.

## 2. Install

Pick one. With both, `/rex-fork` and `/rex-fork:rex-fork` both show up.

### As a plugin: `/rex-fork:rex-fork`

In Claude Code:

```
/plugin marketplace add litriggy/rex-fork
/plugin install rex-fork@rex-fork
```

Or from a terminal:

```sh
claude plugin marketplace add litriggy/rex-fork
claude plugin install rex-fork@rex-fork
```

Restart Claude Code afterwards. A plugin's skill is named after the plugin, so it is `/rex-fork:rex-fork`.

### As a personal skill: `/rex-fork`

```sh
mkdir -p ~/.claude/skills/rex-fork
curl -fsSL https://raw.githubusercontent.com/litriggy/rex-fork/main/skills/rex-fork/SKILL.md \
  -o ~/.claude/skills/rex-fork/SKILL.md
```

For one project only, put it in that project's `.claude/skills/rex-fork/SKILL.md` instead. A new skill is usually picked up at once; if it isn't listed, restart Claude Code.

## 3. Check

1. Start Claude Code in a Rex terminal.
2. Type `/rex-fork` (`/rex-fork:rex-fork` for the plugin). It is listed with the hint `[탭|새 세션|<세션 이름>] [개수] [라벨] [포크에 넘기기|멈춤]`: a tab, a new session or a session's name, then a count, a label, and hand off or stop.
3. Run `/rex-fork 탭` (`탭`: tab). A tab opens in this Rex session with Claude Code continuing the conversation, and the screen stays on the current tab.
4. If the new tab shows the `Accessing workspace` prompt, choose `Yes, I trust this folder` in that tab yourself. In folders where trust isn't remembered, such as your home folder, it shows on every fork.

Depending on the permission mode, Claude asks before running the skill's Bash script. The script uses `rex`, `jq`, `find`, `grep` and `mktemp`, and only reads this session's transcript.

## 4. Update

- Plugin: run these, then restart Claude Code.

  ```sh
  claude plugin marketplace update rex-fork
  claude plugin update rex-fork@rex-fork
  ```

- Personal skill: run the `curl` from 2 again.

## 5. Uninstall

- Plugin:

  ```sh
  claude plugin uninstall rex-fork@rex-fork
  claude plugin marketplace remove rex-fork
  ```

- Personal skill: `rm -r ~/.claude/skills/rex-fork`

## 6. Troubleshooting

The skill's messages are in Korean, so the rows quote them as they appear, with their meaning.

| Problem | Fix |
|---|---|
| `/rex-fork` isn't listed | Check that the file is at `~/.claude/skills/rex-fork/SKILL.md` and restart Claude Code. Installed as a plugin, look for `/rex-fork:rex-fork`. |
| `이 Claude는 Rex 터미널 안에서 돌고 있지 않음` (this Claude isn't running in a Rex terminal) | Claude Code is running outside Rex, in another terminal or an IDE. Start it in a Rex terminal. |
| `rex: command not found` | You're outside a Rex terminal. Inside one, Rex puts `rex` on the `PATH`. |
| The fork tab opens and closes at once | Usually the new shell can't find `claude`. Check with `rex new rex-fork-check --interactive --keep-open -- claude --version`, open the `rex-fork-check` session to see the output, then `rex kill rex-fork-check`. |
| Every fork shows the trust prompt | Expected in folders where trust isn't remembered, such as your home folder. A project folder asks once. |
| `세션 기록을 찾지 못함` (session transcript not found) | The transcript must be under `~/.claude/projects`, or under `projects` in `CLAUDE_CONFIG_DIR` if you set it. |
| `jq: command not found` | `brew install jq` |
| A handed-off task doesn't start | Check that you chose Yes at that tab's trust prompt. If it still waits, press Enter in that tab or tell it to carry on with the work. |
