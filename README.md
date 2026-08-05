# encore-roots

Opt-in tooling for managing the Encore daemon's persisted worktree registrations on macOS.

This is a **temporary bridge while Encore is being retired**. It exists because the Encore
daemon does not scale to many git worktrees; once Encore is gone, uninstall this and forget it
ever existed.

## The problem: "too many open files"

Encore runs a single global daemon per machine. Every app root it ever discovers — including
every git worktree that contains a copy of the app — is persisted in a local registry
(`~/Library/Application Support/encore/encore.db`, table `app`). On startup the daemon
**recursively watches every registered root**, holding file descriptors for each directory.

With a handful of worktrees of a large repo, the daemon's descriptor count exceeds the macOS
per-process limit and Encore commands start failing with `too many open files`. Deleting a
worktree does not help: its registration stays in the database and the daemon keeps trying to
watch it.

`encore-roots` inspects that registry and prunes registrations safely.

## Install

```bash
git clone https://github.com/fedeval/encore-roots.git
cd encore-roots
./install
```

The installer is idempotent. It places the canonical package under
`~/.local/share/encore-roots` and symlinks it into:

- `~/.local/bin/encore-roots` — the CLI
- `~/.codex/skills/encore-roots` — Codex agent skill
- `~/.claude/skills/encore-roots` — Claude Code agent skill

It never overwrites unrelated files: anything it replaces is recognizably a previous
encore-roots installation and is moved into `~/.local/share/encore-roots-backups/<timestamp>/`
first. If `~/.local/bin` is not on your PATH it prints instructions rather than editing your
shell configuration.

To remove everything the installer created:

```bash
./uninstall
```

The uninstaller only deletes symlinks that point into the canonical installation and a
canonical directory carrying the installer's marker file; it refuses anything it does not
recognize and never deletes backups.

## Commands

```bash
# Show every persisted root, its last update, and whether it still exists on disk
encore-roots list

# Also show daemon PID, the descriptor limit, total descriptors, and per-root counts
encore-roots doctor

# Preview keeping the current worktree's app and pruning all other registrations
encore-roots focus --dry-run

# Apply the focus: prune, restart only the exact Encore daemon, wait for readiness
encore-roots focus

# Keep one additional worktree registered (repeatable)
encore-roots focus --keep /absolute/path/to/other/worktree

# Remove exactly one registration without restarting the daemon
encore-roots forget /absolute/path/to/worktree
```

`list`, `doctor`, and `focus --dry-run` are read-only. `list --json` and `doctor --json`
produce machine-readable output.

`focus` and `forget` accept a repository root, its `platform` directory, or the `encore.app`
path, and resolve the current directory the same way.

## Safety behavior

- **Exact daemon matching only.** The daemon to restart is identified by its exact
  `encore daemon -f` argument vector; if the match is ambiguous (multiple daemons), the tool
  aborts. It never uses `pkill`, `killall`, or a guessed PID.
- **Database backups before every mutation.** Each `focus`/`forget` writes a timestamped
  SQLite backup to `~/Library/Caches/encore-roots/backups/` before changing anything.
- **Refusal while Encore clients are active.** `focus` aborts without changes if any Encore
  client process (`encore run`, `encore test`, `encore check`, …) is running, so it cannot
  yank the registry out from under live work.
- **Graceful restart with readiness wait.** After pruning, `focus` stops the daemon with
  SIGTERM only, starts a fresh one, and waits 30 seconds by default (`--wait` to adjust) before
  verifying the surviving registrations.
- `forget` never restarts the daemon at all, so it is safe to run from deletion hooks while
  other Encore work is in flight.

## Orca worktree cleanup

Configure this as the repository's **local Archive Script** in the Orca app so deleting a
worktree also removes its Encore registration:

```bash
encore-roots forget "$ORCA_WORKTREE_PATH"
```

Keep it as a local script — **no shared `orca.yaml` is needed** (or wanted) for this personal,
opt-in workaround. Orca runs local archive scripts as trusted, with the worktree as the current
directory and `ORCA_WORKTREE_PATH` exported, before removing the directory. An unregistered
worktree is harmless: `forget` reports no match and exits successfully.

Note: deleting a worktree via the Orca **CLI** skips hooks by default; pass `--run-hooks`:

```bash
orca worktree rm --worktree <selector> --run-hooks
```

## Agent skill

`skill/` is an agent skill (for Codex and Claude Code) that teaches the agent the same
workflow and safety rules, so "Encore says too many open files" in a coding session resolves
via `doctor` → `focus --dry-run` → `focus` instead of `pkill`. The installer wires it into both
agents' skill directories automatically.
