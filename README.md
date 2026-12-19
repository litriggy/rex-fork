# rex-fork

**English** · [한국어](README.ko.md)

A Claude Code skill that forks the running Claude Code session into [Rex](https://www.superlogical.com/rex): as a tab in the current Rex session, as a new Rex session, or as several tabs at once. Called mid-task, it lets either this session or the fork carry on with the work. Claude Code has to be running inside a Rex terminal.

The skill's instructions are in Korean, and so are its argument words, its questions and its messages. The examples below use those words.

To fork with one key, without waiting for Claude, use the Rex module [rex-agent-fork](https://github.com/litriggy/rex-agent-fork). The two work side by side.

## Install

As a plugin, in Claude Code:

```
/plugin marketplace add litriggy/rex-fork
/plugin install rex-fork@rex-fork
```

Installed as a plugin, the skill is `/rex-fork:rex-fork`; as a personal skill, it is `/rex-fork`. [INSTALL.md](INSTALL.md) covers the requirements, installing it as a personal skill, checking the install, updating, uninstalling and troubleshooting.

## Usage

```
/rex-fork                       # asks where and how many
/rex-fork 탭                    # one tab in this Rex session (탭: tab)
/rex-fork 탭 2                  # two tabs
/rex-fork 새 세션 3 auth-fork   # a new Rex session (새 세션) named auth-fork, with three tabs
/rex-fork my-project            # a tab in the existing session "my-project"
/rex-fork 탭 포크에 넘기기      # the fork takes over the work in progress (포크에 넘기기: hand off)
/rex-fork 탭 멈춤               # nobody carries on (멈춤: stop)
```

The skill runs only when you type it; Claude doesn't start it on its own.

### When called mid-task

| Work in progress | What happens |
|---|---|
| This session carries on (default) | The fork takes the conversation and waits for input. This session picks up where it stopped. |
| Hand off to the fork (`포크에 넘기기`) | The first fork gets a note with the request, what is done and what is left, and starts on it. This session stops. |
| Stop (`멈춤`) | Neither carries on. |

Only one side carries on, because two sessions doing the same work in one folder overwrite each other's changes. Work that depends on this session's background tasks or agents stays here.

## Limitations

- Only the conversation carries over, not running background agents or pending permission prompts.
- A fork takes the conversation as it stands when the fork starts, or when its folder trust prompt is answered if one shows, so it can include what was said after `/rex-fork`. In folders where Claude Code doesn't remember trust, such as your home folder, every fork shows that prompt. Answer it in the fork's tab: the skill never answers it for you.
- It isn't confirmed yet that a handed-off note is sent by itself after the trust prompt. If it isn't, press Enter in that tab or tell it to carry on.
- It isn't confirmed whether `/rex-fork` typed while Claude is working runs at once or after the current turn. To fork right away, press Esc first.

## License

MIT
