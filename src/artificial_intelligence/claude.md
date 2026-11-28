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
| `sessions` | the registry of running processes: peer sessions (`ListAgents`, `SendMessage`) see each other across the accounts (see below) |
| `plugins/installed_plugins.json`, `known_marketplaces.json`, `marketplaces`, `cache`, `store`, `plugin-directory-cache-v2.json` | the installed plugins: the shared `settings.json` enables plugins, so a separate plugin directory left them enabled but not installed on `claude2` (`claude2 plugin list` now shows the same as `claude plugin list`) |

Left separate, on purpose: `.claude.json` (the account's login state), `session-env`,
`cache`, `backups` and `plugins/synced` (its entries are named `<id>_<id>`, which
looks like account-synced plugins; not verified).

The folder-trust answers ("do you trust this folder") are stored per profile in
its `.claude.json`, under `projects.<path>.hasTrustDialogAccepted`, so a new
profile asks again in every directory. On 2026-11-28 the flag was copied for the
105 directories trusted under `claude` into `~/.claude-2/.claude.json` (only that
flag, with the file closed and a backup `.claude.json.pre-trust-*` beside it); to
repeat it, close every `claude2` first, because a running one rewrites that file.

`sessions` is not needed to resume: `~/.claude/sessions/<pid>.json` is the
registry of running Claude processes (pid, session id, directory, version,
`peerProtocol`), the one peer sessions use to see and message each other
(`ListAgents`, `SendMessage`). Resuming reads the session logs in `projects`.

Peers across the accounts need a SHARED `sessions` (tested 2026-11-28): with
two registries a `claude2` session was registered in `~/.claude-2/sessions` and
did not appear in `ListAgents` of a `claude` session. After `~/.claude-2/sessions`
was made a link to `~/.claude/sessions` and `claude2` restarted, the `claude2`
session appeared in `ListAgents` and a `SendMessage` from the `claude` session
to it was delivered (success). A running process registers at its start, so a
session started before the link must be restarted. Not tested: a message from
the `claude2` session back to a `claude` session, and the per-session `.key`
files with two accounts (no authentication error was seen).

### Continue a session on the other account

`claude2 --continue` resumes the latest session of the current directory,
whichever account started it, and keeps the SAME session id (tested in print
mode: the id printed after `--continue` was the id of the session started with
`claude`), so it appends to the same transcript; `claude2 --resume` lists the sessions to pick
from. Tested 2026-11-28: a session started with `claude` (a code word) was
continued with `~/scripts/claude2 -p --continue` in the same directory, the same
session id, and the answer used the earlier turn. The resumed session runs on
the account that resumes it. Two live processes on one session id (the original
and the continued one) both write to that transcript: use one at a time, or start
the second with `--fork-session` for a copy under a new id (not tested). The
prompt cache is per account, so the first turn
on the other account may be counted without a cache (the size of that cost was
not measured).

Created 2026-11-28. The old entries were moved to
`~/.claude-2/.pre-link-YYYYMMDD-HHMMSS/`; undoing it is removing the links and
moving them back. Verified: a session written under `claude2` appeared in
`~/.claude/projects`. Not verified: two processes writing `settings.json` at
the same moment (appending to `history.jsonl` is harmless).

The script's own comment still says login, settings and history live in
`~/.claude-2`; that was true before the links.

## Rozmowy

- [Rozmowa o świadomości, bólu i prawdzie (2026-11-25)](claude_rozmowa_o_swiadomosci.md)
