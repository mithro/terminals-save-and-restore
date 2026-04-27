# Plan 01 — Original `kitty-sessions` Design (v1)

**Status:** ✅ Built (2026-02-18). Preserved here as a historical reference and as the canonical specification of the current behaviour.
**Source:** `~/.claude/plans/eventual-zooming-stallman.md` (10 024 chars), drafted in [session 1](../sessions/01-2026-02-17-design-research.md), implemented in [session 2](../sessions/02-2026-02-18-implementation.md).
**Live artifact:** `kitty-sessions` (947 lines).

This plan is *closed*. Do not extend it. Future enhancements live in plans 02–07.

---

## 1. Motivation

After a system restart or crash, restoring a multi-window kitty + tmux + claude-code environment by hand is tedious. The user already had `~/local/chrome/chrome-workspaces` solving the analogous problem for Chrome windows on GNOME workspaces. This project applies the same pattern to terminals, with the additional complication that the *contents* of the terminals (tmux sessions, running programs, scrollback) also need to be restored — not just window placement.

## 2. Scope

**In scope (delivered):**
- Save / restore kitty windows on GNOME workspaces.
- Save / restore tmux sessions, windows, panes (first-pane only) with names + cwds.
- Detect and restart these process types per pane: `shell`, `claude`, `ssh`, `mosh`.
- For claude panes: save the live session UUID; restore via `claude --resume <UUID>`.
- For shell panes: capture scrollback (up to 10 000 lines) and replay it via `cat … ; exec bash -l`.
- Single Python file, two subcommands (`save`, `restore`).
- `restore --dry-run` to preview commands without executing them.

**Explicitly out of scope (deferred to other plans):**
- Multi-pane layouts (only the first pane is restored — see plan 06).
- Window geometry beyond workspace assignment (see plan 06).
- Auto-save / scheduling (see plan 07).
- Modular re-use as separate libraries (see plan 03).
- History — every save overwrites `state.json` (see plan 04).
- SSH beyond raw command-line replay (see plan 05).

## 3. Approach

Single-file Python script modelled directly on `chrome-workspaces`. Two subcommands plus argparse. State lives at `~/.local/state/kitty-sessions/state.json` with a sibling `scrollback/` directory of per-pane `SESSION_W_P.txt` files.

### Data sources

| Data needed | Source |
|---|---|
| Kitty OS windows + tabs + PIDs + cmdlines | `kitty @ ls` (remote control, JSON) |
| GNOME workspace per kitty window | D-Bus `org.gnome.Shell.Extensions.Windows` |
| tmux sessions, windows, panes, paths, commands | `tmux list-sessions/windows/panes -F` |
| What's running in each pane | `/proc/PID/task/PID/children` + `/proc/PID/cmdline` |
| Claude session IDs | `~/.claude/projects/<encoded-cwd>/<UUID>.jsonl` files |
| Pane scrollback | `tmux capture-pane -t S:W.P -S -10000 -p` |

### Save algorithm (7 steps)

1. Glob `/run/user/$UID/kitty-*` sockets; `kitty @ --to SOCKET ls`; parse JSON.
2. D-Bus `List()` → filter `wm_class == "kitty"` → match to step-1 windows by title.
3. Enumerate tmux state via `-F` format strings.
4. Per pane: walk `/proc` to find foreground leaf; classify into shell/ssh/mosh/claude.
5. For claude panes: encode cwd to project-dir name; list `*.jsonl` (excluding `agent-*`); prefer files modified < 5 min ago.
6. For non-claude panes: capture scrollback to `SESSION_W_P.txt`.
7. Write `state.json` + scrollback files.

### Restore algorithm

1. Load `state.json`; bail if missing.
2. For each saved tmux session: `tmux has-session -t S` → if exists, **skip the entire session** (don't clobber). Else create via `tmux new-session -d -s S -n FIRST -c PATH` then `tmux new-window -t S:i -n NAME -c PATH` for the rest.
3. Per pane, by `process.type`:
   - `shell` → `tmux send-keys 'cat SCROLLBACK_FILE; exec bash -l' Enter`.
   - `claude` → `tmux send-keys 'claude --resume <UUID>' Enter` (fallback `--continue`).
   - `ssh` / `mosh` → `tmux send-keys '<full saved argv>' Enter`.
4. Per kitty window: `kitty --detach tmux attach -t S` → poll D-Bus up to 10× at 1 s for the new window → `MoveToWorkspace(wid, ws)`.

### Host configuration required

- `kitty.conf` must include `allow_remote_control socket-only` and `listen_on unix:/run/user/1000/kitty-{kitty_pid}` (applied in session 2).
- `python3-gi` (GObject Introspection) must be available; the script invokes via `#!/usr/bin/env python3` to use system Python (not `uv run`, which has no `gi`).
- GNOME Shell `window-calls` extension must be installed.

## 4. Tasks (all ✅ done)

- [x] Update `kitty.conf` with remote-control + listen_on
- [x] Implement `cmd_save`
- [x] Implement `cmd_restore`
- [x] Implement `--dry-run`
- [x] Verify save against real state (5 sessions, 20 panes, 10 claude UUIDs resolved)
- [x] Verify `restore --dry-run` against synthetic state (correct command synthesis for shell + claude + ssh)

## 5. Locked-in decisions (from session 1's `AskUserQuestion`)

- **SSH restore granularity:** full `/proc/PID/cmdline` (not just `ssh hostname`).
- **Kitty remote control:** enabled (`socket-only`, not `yes`).
- **Auto-save interval:** 2 minutes (not yet implemented — see plan 07).

## 6. Known unfinished items in this plan

These are referenced by other plans:

- Systemd `.service` + `.timer` units were specified but never written. → Plan 07.
- Live (non-`--dry-run`) restore test was never run. → Plan 02 (integration test) and Plan 06 (multi-pane work will exercise it).
- Two-claudes-in-one-cwd disambiguation was identified but not validated; the claude-UUID heuristic is still mtime-based with no tie-breaker. → Plan 06 (reliability).
