---
name: encore-roots
description: Inspect and safely prune the Encore daemon's persisted app-root registrations on macOS. Use when Encore reports "too many open files", when several worktrees containing the same Encore app have accumulated, when a deleted worktree remains registered, or when configuring Orca worktree archive cleanup. Also use when asked which worktrees Encore is watching or how to reduce its file-descriptor usage.
---

# Encore Roots

Use the installed `encore-roots` command. It edits only Encore's local app registry; it never deletes a worktree or project file.

## Safety rules

- Start with `encore-roots list`; use `encore-roots doctor` when descriptor totals matter.
- Never use `pkill`, `killall`, or a guessed PID for this problem.
- Treat `list`, `doctor`, and `focus --dry-run` as read-only.
- Do not run `focus` unless the user has authorized mitigation. If they requested investigation or a report only, stop after read-only commands.
- `focus` refuses to proceed while an Encore client such as `encore run`, `encore test`, or `encore check` is active. Do not bypass that protection.
- Preserve a second worktree with `--keep PATH` when the user needs one app running while another worktree runs tests.
- Use `forget`, not `focus`, from deletion hooks. `forget` removes the database registration without restarting the daemon, so it cannot interrupt another active Encore process.

## Commands

```bash
# Show every persisted root, its last update, and whether it still exists
encore-roots list

# Include daemon PID, descriptor limit, total descriptors, and per-root counts
encore-roots doctor

# Preview keeping the current worktree's platform app and pruning all others
encore-roots focus --dry-run

# Apply that focus, restart only the exact Encore daemon, then wait for readiness
encore-roots focus

# Keep one additional worktree registered
encore-roots focus --keep /absolute/path/to/other/worktree

# Remove exactly one registration without restarting Encore
encore-roots forget /absolute/path/to/worktree

# Machine-readable output
encore-roots list --json
encore-roots doctor --json
```

`focus` accepts a repository root, its `platform` directory, or its `encore.app` path. It resolves the current directory the same way. Every mutation creates a timestamped SQLite backup under `~/Library/Caches/encore-roots/backups/`.

## Too-many-open-files workflow

1. Run `encore-roots doctor`.
2. Explain which roots and descriptor counts are responsible.
3. If mitigation is authorized, stop any active Encore run/test command.
4. Run `encore-roots focus --dry-run` from the worktree that should remain active.
5. Apply `encore-roots focus`, adding `--keep` only for worktrees the user needs concurrently.
6. Retry only the originally failing command.

## Orca archive cleanup

Configure this as the repository's **local Archive Script** in the Orca app:

```bash
encore-roots forget "$ORCA_WORKTREE_PATH"
```

Keep it local; do not add a shared `orca.yaml` for this personal workaround. Orca treats local scripts as trusted, so deleting the worktree in the app runs it before removing the directory.

Orca CLI deletion skips hooks by default, so use:

```bash
orca worktree rm --worktree <selector> --run-hooks
```

The archive hook runs before deletion with the worktree as its current directory and exposes `ORCA_WORKTREE_PATH`. A failed or absent registration is harmless: `forget` reports no match and exits successfully.

## What the command changes

Encore stores app roots in `~/Library/Application Support/encore/encore.db`, table `app`. The daemon recursively watches all rows when it starts. `forget` deletes one exact row. `focus` backs up the database, deletes every row except the selected roots, gracefully terminates only an unambiguous `encore daemon -f` process, starts it again with `encore daemon`, and waits 30 seconds by default.
