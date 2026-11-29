# Claude

## Claude Code CLI

### Tab completion of paths

Tab does not complete paths in plain prompt text, so `~/Downlo<Tab>` does nothing.
It only works in two places:

1. After `@` (file/directory mention): `@~/Downlo<Tab>`.
   If `~` is not expanded, use the full path (`@/Users/me/Downlo<Tab>`)
   or a path relative to the working directory (`@Downlo<Tab>`).
2. In bash mode (line starting with `!`): `! ls ~/Downlo<Tab>`.

### Fullscreen renderer: `/tui fullscreen`

Why: text selected in the default renderer was pasted with a hard newline (and
the two-space indent) where the screen only wrapped it. Claude Code writes those
line breaks itself, so the terminal cannot join them.

```
/tui fullscreen   # switch and relaunch with the same conversation
/tui default      # back
```

Checked on 2026-11-29 with 2.1.332 in Ghostty: two samples pasted in fullscreen
(one by selecting, one with Cmd+C) had no newline; it was not confirmed that
they crossed a wrap. The documentation does not say that copying joins wrapped
lines.

Other ways, not tested: `/copy` (copies the last response instead of the screen;
`/copy 2` the one before), or ask Claude to write the text to a file or to
`pbcopy`.

What changes, according to the
[documentation](https://code.claude.com/docs/en/fullscreen) (a research
preview):

- It draws on the alternate screen, like `vim`; the input box stays at the
  bottom, with less flicker.
- Claude Code scrolls: the wheel, PgUp/PgDn, Ctrl+Home, Ctrl+End.
- Cmd+F of the terminal does not see the conversation: Ctrl+O, then `/`; `[`
  there writes the conversation to the terminal's scrollback.
- It captures the mouse. A selection is copied on release (`pbcopy`; OSC 52 over
  SSH); "Copy on select" in `/config` turns that off. Shift+drag is the
  terminal's own selection.
- `CLAUDE_CODE_DISABLE_MOUSE=1` leaves the mouse to the terminal.
- In tmux: the wheel needs `set -g mouse on`; do not use it in `tmux -CC`.

Inside other programs (from reading source and documentation, nothing run):

- herdr (0.9.3, my fork): should work. It passes the mouse, the wheel and
  OSC 52 through, and while Claude captures the mouse Claude does the selecting.
  Shift+drag selects across the whole screen, side bar included.
- rr2-deck: it has no interface yet, so Claude cannot run in it; the needs are
  queued there (item `wqiefh`).

## Two subscriptions: `claude`, `claude1` and `claude2`

| Command | Account |
| --- | --- |
| `claude` | picked at start (see below) |
| `claude1` | always the first (`~/.claude`), also from a shell inside a second-account session |
| `claude2` | always the second (`CLAUDE_CONFIG_DIR=~/.claude-2`) |

Every argument goes to Claude Code. All three are scripts, so they also work in
a program that starts the agent itself (rr2), unlike a shell alias.

```sh
# ~/scripts/claude1
exec env -u CLAUDE_CONFIG_DIR CLAUDE_ACCOUNT=1 claude "$@"
# ~/scripts/claude2
exec env CLAUDE_CONFIG_DIR="$HOME/.claude-2" claude "$@"
```

### Automatic choice

`~/scripts/claude-account/claude` is a `claude` that comes first in `PATH`
(added in `~/.zshenv`) and runs the next one:

1. `CLAUDE_CONFIG_DIR` already set: nothing is changed.
2. `CLAUDE_ACCOUNT=1` or `2`: that account.
3. Otherwise the second account when the first one's weekly use is 90% or more,
   else the first. The figure comes from the store of `ai-usage` (a dotfiles
   script that a launchd service runs every 10 minutes)
   (`~/.local/state/ai-usage/store.json`), read once per start; the second
   account's use is not read. Without the figure (no file, no `jq`, an error on
   the account, an expired window) it takes the first.

`--continue` and `--resume` are picked the same way, since both accounts share
the sessions. AgentDeck chooses the account of its own tabs in its server; that
is described in its repository.

A program whose `PATH` was set before `~/.zshenv` had the line (a long-running
process) does not use the picker until it is restarted from a new environment.

### Up arrow: only this session's prompts

The history file is shared, so without a filter Up recalls the prompts of every
Claude in the project, from both accounts.
`~/personal_projects/claude-own-history` (`bin/` put before `PATH` in
`~/.zshrc`) makes Up recall only the prompts of the sessions the running process
has had; Ctrl+R is meant to keep searching everything. Its README says how it
works.

- A caller's own `--settings` (AgentDeck tabs pass one) is merged with the
  filter's `SessionStart` hook into one flag, with `jq`.
- Not filtered: `claude "a prompt"` (a first argument that is not a flag is
  taken for a subcommand), print mode, subcommands.
- A Claude Code update can switch the filter off without any message: on 2.1.332
  the history file started being opened with numeric flags (fixed 2026-11-28,
  commit `19b2e4e`). Symptom: Up shows prompts of other sessions. Run with
  `CLAUDE_OWN_HISTORY_DEBUG=1`, press Up, and look for `history read:
  up-arrow` in `~/.local/state/claude-own-history/debug.log`.
- A running session keeps what it started with: restart it after a change.

Checked on 2026-11-28 with 2.1.332 through `claude`, `claude1` and `claude2`:
with one session marked as own, Up showed only its prompts (`History 4/4` in a
project with 472). A real AgentDeck tab was not tried, only the same arguments.

### Login

Each configuration directory has its own login: on macOS the credential is a
separate Keychain entry per `CLAUDE_CONFIG_DIR`. Log in once with `claude2`
and `/login`; a profile that is not logged in makes headless runs fail with
"the profile loses the login". Check with
`CLAUDE_CONFIG_DIR=$HOME/.claude-2 claude -p 'Reply with the single word: ok'`.

### MCP servers, for example fff

`claude mcp add -s user` writes into the `.claude.json` of the current
configuration directory, which is not linked (it holds the account too). A
server added under one subscription is therefore missing under the other:
register it in each. For [fff](https://github.com/dmtrKovalenko/fff.nvim)
(`fff-mcp`, a file search server):

```sh
# first account (~/.claude.json)
claude1 mcp add -s user fff -- fff-mcp
# second account (~/.claude-2/.claude.json)
claude2 mcp add -s user fff -- fff-mcp

# check each, from inside a repository
claude1 mcp get fff
claude2 mcp get fff
```

`~/scripts/claude2-setup` (in the dotfiles) does the second registration when
the first account has the server, so on a new machine: register it in the first
account, then run the script. It is safe to run again.

- `claude mcp get fff` run in the home directory shows `Failed to connect`
  (`CONNECTION_CLOSED`) under both accounts; in a repository it shows
  `Connected` (checked 2026-11-29, fff-mcp 0.11.0).
- A running session does not get the new tools: start a new one.
- A hook that sends shell searches to fff must check that the session has the
  tools, not only that `fff-mcp` is installed: otherwise a session without them
  has its `grep` denied and nothing to use instead.

### One set of sessions for both

`~/.claude-2` links these to `~/.claude`, so both accounts use the same
sessions, memory, instructions and settings:

| Linked | What it gives |
| --- | --- |
| `projects` | the session logs and the per-project memory: `--resume` finds the same sessions under either account (a session file is not tied to an account) |
| `history.jsonl` | the prompt history |
| `paste-cache` | the text of large pastes, which history entries refer to |
| `CLAUDE.md`, `rules`, `skills`, `hooks` | the global instructions, rules, skills and hooks |
| `settings.json`, `settings.local.json`, `keybindings.json` | the settings (so also the theme) |
| `sessions` | the registry of running processes: peer sessions (`ListAgents`, `SendMessage`) see each other across the accounts (see below) |
| `plugins/installed_plugins.json`, `known_marketplaces.json`, `marketplaces`, `cache`, `store`, `plugin-directory-cache-v2.json` | the installed plugins: the shared `settings.json` enables plugins, so a separate plugin directory left them enabled but not installed on `claude2` (`claude2 plugin list` now shows the same as `claude plugin list`) |

Left separate, on purpose: `.claude.json` (the account's login state), `session-env`,
`cache`, `backups`, `file-history` and `plugins/synced` (the last one's entries
are named `<id>_<id>`, which looks like account-synced plugins; not verified).
`file-history` holds the file
checkpoints of `/rewind`, so a session resumed on the other account may not
find its older checkpoints (not tested).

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

Plain `claude -c` or `claude --resume` picks the account like any start; use
`claude1` or `claude2` to choose it.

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

Created 2026-11-28 (`paste-cache` the same day, by
`ln -s ~/.claude/paste-cache ~/.claude-2/paste-cache`; there was nothing to
move, and removing the link undoes it). The old entries were moved to
`~/.claude-2/.pre-link-YYYYMMDD-HHMMSS/`; undoing it is removing the links and
moving them back. Verified: a session written under `claude2` appeared in
`~/.claude/projects`. Not verified: two processes writing `settings.json` at
the same moment (appending to `history.jsonl` is harmless).

The comment in `claude2` still says login, settings and history live in
`~/.claude-2`; since the links only the login and the entries left separate do.

## Rozmowy

- [Rozmowa o świadomości, bólu i prawdzie (2026-11-25)](claude_rozmowa_o_swiadomosci.md)
