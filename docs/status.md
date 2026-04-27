# Status — Planned vs. Current

**As of:** 2026-04-27 (4 months after the original design session, ~6 weeks after publication).

This document is the single-page answer to *"what's actually done vs. what was planned?"*. Use it to triage what to pick up next.

For the underlying narrative, see [`docs/sessions/`](sessions/). For the forward-looking work, see [`docs/plans/`](plans/).

---

## TL;DR

- **v1 design (Plan 01) is shipped and works** for the common case (single-pane tmux windows, claude/ssh/mosh detection, scrollback for shells, GNOME workspace placement).
- **Nothing has changed in the source tree since 2026-03-13** (publication day). `git log` still shows the same 5 commits + `v0.0` tag from session 3.
- **All seven forward-looking plans (02–07) are pending.** No work has begun on packaging, testing, modular layers, SQLite, SSH expansion, restore-completeness, or automation.
- **One known correctness gap that bites today:** restore is first-pane-only — splits silently disappear. (Plan 06.)
- **One known operational gap that bites today:** there is **no auto-save**, so any unsaved state vanishes on a crash. (Plan 07, blocked on Plan 04.)
- **One known testing gap that hides bugs:** `restore` has *never* been run end-to-end without `--dry-run`. (Plan 02 / Plan 06.)

---

## Repository state (verified 2026-04-27)

```
$ git log --oneline
6ad8d11 Add TODO items for SQLite storage, modular architecture, and SSH support
0f59e7a Add TODO.md with identified gaps
34634b5 Add existing kitty-sessions script
f8b291b Add .gitignore for Python project
dac7702 Initial commit with README and Apache 2.0 license

$ git describe --tags
v0.0-4-g6ad8d11

$ ls
LICENSE  README.md  TODO.md  kitty-sessions  .gitignore  .git/  .claude/
```

The five commits and the `v0.0` tag all date from session 3 (2026-03-13). No further commits have been made; the repo is exactly the state the publication session left it in.

`kitty-sessions`: 947 lines, 31 896 bytes, mode 0755, mtime 2026-02-18 19:59 (untouched since session 2).

---

## Plan-by-plan status

| # | Plan | Status | What's done | What's blocking |
|---|---|---|---|---|
| 01 | [Original design (v1)](plans/01-original-design.md) | ✅ **Done** | Save + restore + `--dry-run`; all three session-2 bugs fixed; verified against real state. | — (closed plan; deferred items rolled into 06/07) |
| 02 | [Packaging and testing](plans/02-packaging-and-testing.md) | ⏳ **Pending** | Nothing. The script remains a single 947-line file at the repo root. | — (no upstream dependency; this is the foundation) |
| 03 | [Modular architecture](plans/03-modular-architecture.md) | ⏳ **Pending** | Nothing. | Wants Plan 02's test infra in place first. |
| 04 | [Storage and history](plans/04-storage-and-history.md) | ⏳ **Pending** | Nothing — every save still overwrites `state.json`. | Soft dependency on Plan 02 (tests) and Plan 03 (modular boundaries). |
| 05 | [SSH deep support](plans/05-ssh-deep-support.md) | ⏳ **Pending** | Today's SSH support is raw-argv replay only. | Easier after Plan 03 lands a dedicated SSH layer. |
| 06 | [Restore and reliability](plans/06-restore-and-reliability.md) | ⏳ **Pending** | Today's restore is first-pane-only and has limited error handling. | Soft dependencies on Plans 02 and 04. |
| 07 | [Automation](plans/07-automation.md) | ⏳ **Pending** | No systemd units, no auto-save, no rotation. | **Hard** dependency on Plan 04 — without history, an auto-save timer would over-write the only good snapshot. |

---

## TODO.md, item by item

The current [TODO.md](../TODO.md) has 26 unchecked items across 8 sections. Status of each:

### Project Structure (4 items) → Plan 02
| Item | Status | Evidence |
|---|---|---|
| Add `pyproject.toml` with project metadata and dependencies | ⏳ | No `pyproject.toml` in repo. |
| Restructure into a Python package (`src/` layout or flat package) | ⏳ | Single-file script at repo root. |
| Add entry point so `kitty-sessions` is installable via `pip install` | ⏳ | No `[project.scripts]` table. |
| Add CLAUDE.md with project-specific instructions | ⏳ | No `CLAUDE.md` at repo root. |

### Testing (8 items) → Plan 02
| Item | Status | Evidence |
|---|---|---|
| Add test infrastructure (pytest, fixtures) | ⏳ | No `tests/`, no `conftest.py`. |
| Unit tests for process tree walking | ⏳ | None exist. |
| Unit tests for process classification | ⏳ | None exist. |
| Unit tests for Claude session ID detection | ⏳ | None exist. |
| Unit tests for tmux data parsing | ⏳ | None exist. |
| Unit tests for kitty-to-tmux session matching | ⏳ | None exist. |
| Unit tests for pane startup command building | ⏳ | None exist. |
| Integration tests for save/restore round-trip | ⏳ | None exist. |

### Restore Completeness (3 items) → Plan 06
| Item | Status | Evidence |
|---|---|---|
| Restore multi-pane layouts | ⏳ | `cmd_restore` only invokes `_create_tmux_window` for the first pane per window; layout string is recorded but never applied via `select-layout`. |
| Handle additional panes beyond the first | ⏳ | Same — splits are silently dropped on restore. |
| Restore window geometry (size/position) | ⏳ | Geometry is captured per kitty window in `match_kitty_to_workspaces` but never applied beyond `MoveToWorkspace`. |

### Reliability (4 items) → Plan 06
| Item | Status | Evidence |
|---|---|---|
| Handle kitty windows not matched to any tmux session | ⏳ | These get `tmux_session=None`; restore ignores them. |
| Better error handling when D-Bus is unavailable | ⏳ | `get_bus()` raises bare exceptions; caller has no graceful degradation. |
| Handle stale kitty sockets | ⏳ | `find_kitty_sockets()` returns whatever's in `/run/user/$UID/`; no liveness check. |
| Validate saved state before restore | ⏳ | No schema-version field; no required-key check. |

### Storage (1 item) → Plan 04
| Item | Status | Evidence |
|---|---|---|
| Store all terminal session information in a SQLite database so that history is preserved | ⏳ | Every save still calls `json.dump` to `state.json`, overwriting the previous snapshot. |

### Modular Architecture (1 composite item) → Plan 03
| Item | Status | Evidence |
|---|---|---|
| Restructure into composable layers (claude / tmux / tmux+claude / kitty), each usable standalone or composed | ⏳ | Single 947-line module; no separable layers. |

### SSH Support (5 items) → Plan 05
| Item | Status | Evidence |
|---|---|---|
| Expand SSH session handling beyond simple command replay | ⏳ | Today: `SshPaneInfo` doesn't exist; we capture raw `full_command` argv only. |
| Save SSH connection details (host, port, user, identity, proxy jumps) | ⏳ | Implicit in argv but not parsed. |
| Detect and restore SSH tunnels/port forwards | ⏳ | Replayed if present in argv, no conflict handling. |
| Handle SSH agent forwarding state | ⏳ | `-A` is in argv but no SSH_AUTH_SOCK validation on restore. |
| Support restoring nested tmux-over-SSH sessions | ⏳ | Inner tmux is invisible to the outer save. |

### Automation (3 items) → Plan 07
| Item | Status | Evidence |
|---|---|---|
| Systemd timer or cron job for periodic auto-save | ⏳ | **Specified in Plan 01, scheduled as task 4 of session 2, never written.** No `.service` or `.timer` file in the repo. |
| Save on shutdown/logout hook | ⏳ | None exists. |
| Backup rotation for saved states | ⏳ | Each save just overwrites; "rotation" is meaningful only after Plan 04. |

---

## Items *not* in TODO.md but flagged elsewhere

These came up in session extracts and are not currently tracked in TODO.md. They are folded into the relevant plans:

| Item | First flagged | Plan |
|---|---|---|
| Two-claudes-in-one-cwd disambiguation in `find_claude_session_id` | Session 1, §6 | 06 (reliability) |
| Live (non-`--dry-run`) restore test never run | Session 2, §8 | 02 (integration test) + 06 (multi-pane work) |
| Concurrency guard so a manual save doesn't race a timer-driven save | New (Plan 07) | 07 |
| `kitty-sessions doctor` health-check command (snapshot count, DB size, oldest snapshot age) | New (Plans 06 + 07) | 07 (proposed) |
| `kitty-sessions history list / show / prune / import-legacy` sub-commands | New (Plan 04) | 04 |

---

## Bugs and gaps that bite today

These are *known* defects in the v1 implementation, not just unmet plans.

| What | Severity | Plan | Notes |
|---|---|---|---|
| Restore drops splits — only first pane per window survives | High | 06 | Layout string is saved but never applied. |
| No auto-save → state can be hours stale at crash time | High | 07 | Manual saves only. Plan 01 specified the 2-min timer; never written. |
| Live restore has never been exercised | High | 02 + 06 | All session-2 verification was via `--dry-run`. Real-world behaviour is unverified. |
| Two-claudes-in-one-cwd → wrong UUID resolved | Medium | 06 | Mtime heuristic; no tie-breaker. |
| D-Bus failures abort the whole save | Medium | 06 | No graceful degradation for non-GNOME / Wayland-only / headless. |
| `state.json` overwrite → no history | Medium | 04 | An accidental save after a crash will erase the snapshot you wanted to recover from. |
| Window geometry captured but not applied | Low | 06 | Workspace placement works; size/position are whatever the WM hands out. |
| Stale kitty sockets cause `kitty @ ls` errors | Low | 06 | Crashed kitties leave sockets behind. |

---

## Suggested order of operations

If you're picking this back up cold, the dependency chain says:

1. **Plan 02 (packaging + tests)** — foundation. Everything below is safer with this in place.
2. **Plan 04 (SQLite history)** — gates Plan 07 (auto-save). Also natural carrier for schema validation from Plan 06.
3. **Plan 03 (modular architecture)** — unlocks the cleanest implementations of Plans 05 and 07.
4. **Plan 06 (restore + reliability)** — tackles the live-restore test gap *and* the multi-pane drop bug.
5. **Plan 07 (automation)** — only safe to enable once history (Plan 04) exists.
6. **Plan 05 (SSH deep support)** — independent of the others; easy to slot in when there's appetite for it.

If you only have time for one thing, Plan 02 + the multi-pane fix from Plan 06 deliver the biggest user-visible improvement. If you want to *trust* the tool, Plan 02's integration test is the prerequisite for everything else.

---

## How to refresh this document

- After any commit changes the repo, re-run `git log --oneline` and `git describe --tags` and update §"Repository state".
- After any TODO.md edit, refresh the per-section tables.
- After any session in `docs/sessions/` is added, cross-reference its outcomes here.
- Don't edit this file to claim something is done — change the source tree instead. This file follows reality, not the other way around.
