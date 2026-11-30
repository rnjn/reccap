<p align="center"><img src="docs/logo.svg" width="96" alt="reccap logo"></p>

<h1 align="center">reccap</h1>

<p align="center"><em>pronounced "recap"</em></p>

A daily recap of your Claude Code sessions, across all your machines, as pages in an Obsidian vault.

Each machine renders its own sessions to markdown and pushes them to a private git repo that is also the vault. One command then builds a page per day that lists every session active that day, grouped by machine and repo, with a link to a readable transcript of each.

The command-line tool is called `reccap`.

## What you get

A day page, `daily/2026/11/2026-11-14.md`:

```markdown
## laptop

### payments-api

- 09:12-17:40 · [Fix retry backoff in the webhook sender](../../../sessions/2026-11/14/0912-retry-backoff-fix.md#2026-11-14) · `fix/retry-backoff` · 23 prompts

Last sync: devbox 2026-11-14 19:02 · laptop 2026-11-15 08:55
```

A session page, `sessions/2026-11/14/0912-retry-backoff-fix.md`, with your prompts, Claude's replies, and one line per tool call. Tool output and thinking are left out.

## How it works

- `reccap sync` runs hourly on every machine. It reads the transcripts under `~/.claude/projects/`, renders the ones that changed, asks `claude -p` for a one-line description of each, and commits and pushes them.
- Sessions from all machines share one tree, `sessions/<YYYY-MM>/<DD>/<HHMM>-<name>.md`, where the name comes from the Claude Code session name. Each machine only ever writes its own sessions' files, and the machine is recorded in each file's frontmatter.
- `reccap day` is run by hand. It syncs this machine, pulls the vault, and writes `daily/<YYYY>/<MM>/<date>.md` from every machine's sessions. Notes you add to a day page outside the `reccap:start` and `reccap:end` markers survive a rerun.

There is no server and no database. Session content is pushed as written, with no redaction, so keep the vault repo private.

## Requirements

- Python 3.9 or later. No third-party packages.
- `git`, able to push to the vault repo without a prompt.
- The `claude` CLI, logged in.
- macOS or Linux.

## Install

Create a private git repo for the vault, once. Then on each machine:

```sh
git clone git@github.com:rnjn/reccap.git ~/src/reccap
~/src/reccap/bin/reccap install --vault ~/vaults/reccap --repo-url <vault repo url> --machine <unique-name>
ln -s ~/src/reccap/bin/reccap ~/.local/bin/reccap
```

`install` clones the vault if the path does not exist, writes `~/.reccap/config.json`, schedules the hourly sync, and runs `reccap doctor`. `--machine` defaults to the short hostname and must be unique across machines.

The schedule is a launchd user agent on macOS and a systemd user timer on Linux, with a crontab entry as the fallback.

### Keep more Claude Code history

By default, Claude Code deletes a session after 30 days without activity, so `reccap sync --since` can only backfill sessions that are still there. To keep sessions for a year, add this to `~/.claude/settings.json` on each machine:

```json
"cleanupPeriodDays": 365
```

Sessions deleted before the change cannot be recovered.

## Commands

| Command | Purpose |
| --- | --- |
| `reccap install --vault <path> [--repo-url <url>] [--machine <name>] [--force]` | Set up this machine and schedule sync |
| `reccap sync [--dry-run] [--no-push] [--since YYYY-MM-DD]` | Render changed sessions and push them |
| `reccap day [DATE] [--open] [--no-sync] [--no-pull] [--no-push]` | Build the day page; `DATE` defaults to yesterday |
| `reccap doctor` | Check the setup, one pass or fail line per check |
| `reccap uninstall` | Remove the schedule; the vault and `~/.reccap/` stay |

`--since` reprocesses older transcripts, for backfill. `--open` opens the page in Obsidian.

## Configuration

Settings live in `~/.reccap/config.json`. `install` writes it, and keeps your edits when run again.

| Key | Meaning |
| --- | --- |
| `vault_path` | The vault, and so the output folder |
| `machine` | This machine's name; lowercase letters, digits, and hyphens |
| `transcript_root` | Where Claude Code keeps transcripts; default `~/.claude/projects` |
| `git_bin`, `claude_bin` | Absolute paths, resolved at install time |
| `sync_interval_minutes` | Default 60; run `install` again after changing it |
| `describe_model` | Model for the description call; `null` uses the CLI default |
| `describe_timeout_seconds` | Default 60 |
| `exclude_cwd_prefixes` | Directories whose sessions are never rendered or pushed |

Local state sits beside it: `state.json`, `sync.log`, and `scratch/`. Set `RECCAP_HOME` to use a different folder.

## One-off scripts

`utils/` holds scripts for filling in history. Both read `~/.reccap/config.json`, write into the vault without committing, and are safe to rerun.

| Script | Purpose |
| --- | --- |
| `python3 utils/import_claude_ai.py <conversations.json>` | Turn a claude.ai data export into session files, under the machine name `claude-ai` |
| `python3 utils/backfill_days.py` | Write a day page for every date that has a session |

## Development

```sh
make test
make lint
```

Tests use `unittest`, temporary git repos, and a fake `claude` script; they need no network. The build spec and the implementation plan, with the points where the code departs from the spec, are in `docs/`.

## License

MIT. See [LICENSE](LICENSE).
