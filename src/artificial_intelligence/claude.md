# Claude

## Claude Code CLI

### Tab completion of paths

Tab does not complete paths in plain prompt text, so `~/Downlo<Tab>` does nothing.
It only works in two places:

1. After `@` (file/directory mention): `@~/Downlo<Tab>`.
   If `~` is not expanded, use the full path (`@/Users/me/Downlo<Tab>`)
   or a path relative to the working directory (`@Downlo<Tab>`).
2. In bash mode (line starting with `!`): `! ls ~/Downlo<Tab>`.

## Two subscriptions: `claude` and `claude2`

`~/scripts/claude2` runs Claude Code on the second subscription:

```sh
exec env CLAUDE_CONFIG_DIR="$HOME/.claude-2" claude "$@"
```

Every argument goes to `claude`. `~/.zshrc` has the same thing as an alias
(`alias claude2='CLAUDE_CONFIG_DIR="$HOME/.claude-2" claude'`), but an alias
does not exist in a non-interactive shell, so a program that starts the agent
itself (rr2) needs the script or the variable, not the alias.

### Login

Each configuration directory has its own login: on macOS the credential is a
separate Keychain entry per `CLAUDE_CONFIG_DIR`. Log in once with `claude2`
and `/login`; a profile that is not logged in makes headless runs fail with
"the profile loses the login". Check with
`CLAUDE_CONFIG_DIR=$HOME/.claude-2 claude -p 'Reply with the single word: ok'`.

### One set of sessions for both

`~/.claude-2` links these to `~/.claude`, so both accounts use the same
sessions, memory, instructions and settings:

| Linked | What it gives |
| --- | --- |
| `projects` | the session logs and the per-project memory: `--resume` finds the same sessions under either account (a session file is not tied to an account) |
| `history.jsonl` | the prompt history |
| `CLAUDE.md`, `rules`, `skills`, `hooks` | the global instructions, rules, skills and hooks |
| `settings.json`, `settings.local.json`, `keybindings.json` | the settings (so also the theme) |

Left separate, on purpose: `.claude.json` (the account's login state),
`sessions` and `session-env` (the registry of running processes), `cache`,
`backups` and `plugins`.

Created 2026-11-28. The old entries were moved to
`~/.claude-2/.pre-link-YYYYMMDD-HHMMSS/`; undoing it is removing the links and
moving them back. Verified: a session written under `claude2` appeared in
`~/.claude/projects`. Not verified: two processes writing `settings.json` at
the same moment (appending to `history.jsonl` is harmless).

The script's own comment still says login, settings and history live in
`~/.claude-2`; that was true before the links.

## Rozmowy

- [Rozmowa o świadomości, bólu i prawdzie (2026-11-25)](claude_rozmowa_o_swiadomosci.md)
