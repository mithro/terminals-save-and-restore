# Session 1 — 2026-02-17 — Design and Research

**Phase:** Research and design (no implementation)
**Transcript:** `~/.config/superpowers/conversation-archive/-home-tim-local-tmux-save/199311ea-dfe7-4230-9320-55495b2cfd00.jsonl`
**Session ID:** `199311ea-dfe7-4230-9320-55495b2cfd00`
**Working dir:** `/home/tim/local/tmux-save`
**Started / ended:** 2026-02-17T22:32:52Z → 2026-02-18T05:22:47Z (~6.8 h wall clock; long AFK gaps between agent turns)
**Repo state at start:** empty except `.claude/settings.local.json`
**Repo state at end:** unchanged — no files committed; the only durable artifact is the plan written to `~/.claude/plans/eventual-zooming-stallman.md`

---

## 1. The original ask

The session opened with a single user message:

> In ~/local/chrome we developed a small script which saves the workspaces for all my chrome windows and allows quick restore to their right locations.
>
> Let's create something similar for kitty terminals (restoring them to their correct workspaces) with the added problem that we also need to actually **start** the terminals and recreate what was running inside them. Their are only a couple of programs which need to be handled by the restore:
>  * tmux
>  * ssh
>  * mosh
>  * claude-code
>
> The tool should capture the following:
>  * Details about the kitty terminals that are running.
>  * Details about tmux sessions that are running inside those kitty terminals.
>  * Details about the ssh and mosh sessions that are running inside those kitty terminals.
>  * Details about the windows inside each tmux session, particularly their names and their current working directories.
>  * Details about the claude-code sessions that are running inside the tmux sessions.
>
> It would be ideal if tmux could restore scrollback for each window too.
>
> The restore script should recreate the tmux sessions (if they don't already exist), including recreating the windows inside the tmux session with their names and working directories. If a window had claude-code running inside it then that claude-code should be restored by resuming the coding session, otherwise scrollback should be restored.
>
> Figure out if there are any existing tools which might already have a lot of this functionality.

The only further user input during the session was a single batch of `AskUserQuestion` answers (see §5).

---

## 2. Existing tools surveyed

Two research subagents were dispatched (one for `chrome-workspaces` reading, one for tmux-resurrect / tmuxp / tmuxinator). Findings:

| Tool | Stars | Verdict |
|---|---|---|
| **tmux-resurrect** | 12.5k | Closest match. Saves session/window/pane layout, cwds, command lines, optional scrollback. **Doesn't know about** kitty windows, GNOME workspaces, or `claude --resume`. Pane-content capture buggy in edge cases. |
| **tmuxp** | 4.4k | `freeze` produces YAML, but docs warn it "requires manual adjustment afterwards", causes shell nesting on reload, no scrollback, no application state. |
| **tmuxinator** | 13.4k | Static YAML configs only — no capture-running-state command. Out of scope. |
| **smug** | n/a | Not installed; not investigated past `which`. |
| **kitty `*.session` files** | n/a | Static layouts only; no save-running-state. |

**Conclusion:** no off-the-shelf tool covers the full stack (kitty workspaces + tmux + claude resume + ssh/mosh + scrollback). A custom script is required.

A sweep also confirmed that none of these tools were installed on the host (`~/.tmux/plugins/` did not exist).

---

## 3. System mechanisms verified

### GNOME D-Bus (workspace placement)

Reused the `chrome-workspaces` pattern verbatim:
- Bus: session.
- Name `org.gnome.Shell`, path `/org/gnome/Shell/Extensions/Windows`, interface `org.gnome.Shell.Extensions.Windows` (provided by the `window-calls` extension, already installed).
- `List() -> (s)` returns JSON list of windows: `id`, `title`, `wm_class`, `workspace`, geometry.
- `MoveToWorkspace(uu)` takes (winid, workspace).
- Filter for `wm_class == "kitty"` (instead of `"google-chrome"`).
- Polling pattern: 15 attempts × 2 s with 60 % fuzzy-title fallback.

### Kitty remote control

`kitty @ ls` returns a JSON tree of OS-windows → tabs → windows with PID, cwd, command line, env. **Was disabled** at the start of the session (`/dev/tty` error). Required a `kitty.conf` change:

```
allow_remote_control socket-only
listen_on unix:/run/user/1000/kitty-{kitty_pid}
```

`socket-only` was preferred over `yes` so that programs running inside a kitty window cannot drive remote control — only Unix-socket clients can.

### tmux introspection

Format strings the design relies on:

```
tmux list-sessions  -F '#{session_name}|#{session_windows}|#{session_attached}|#{session_created}'
tmux list-windows   -t S -F '#{window_index}|#{window_name}|#{window_panes}|#{window_layout}'
tmux list-panes     -t S:W -F '#{window_index}|#{pane_index}|#{pane_current_path}|#{pane_current_command}|#{pane_pid}'
tmux capture-pane   -t S:W.P -S -10000 -p     # 10k-line scrollback dump
```

`pane_current_command` reports the immediate child of the pane's shell, so `bash → ssh ...` reports as `bash`. This is why `/proc` walking is non-optional.

### `/proc` process tree walking

For each pane PID:
1. `cat /proc/PID/task/PID/children` to enumerate child PIDs.
2. Recurse to find the foreground leaf.
3. Read `/proc/CHILD/cmdline` (NUL-separated argv) and `/proc/CHILD/comm`.

Live verification showed every claude pane carrying a `bash → claude → npm/node → node` tree; ssh panes carrying `bash → ssh -A -t … exec sh -c …` (with separate `[mux]` ControlMaster processes under `/run/user/1000/kssh-*`).

### Claude Code session storage

- Project dir encoding: `/home/tim/local/X` → `~/.claude/projects/-home-tim-local-X/` (slashes become dashes; **leading dash is preserved**).
- Inside each project dir: `<UUID>.jsonl` files (the conversation), plus optional `<UUID>/subagents/agent-*.jsonl` and `<UUID>/tool-results/*.txt`. `agent-*.jsonl` files are subagent transcripts and must be excluded when matching live sessions.
- `claude --resume <UUID>` resumes a specific session; `claude --continue` resumes the most-recent in cwd; `--session-id <uuid>` lets a caller force a UUID.
- `CLAUDECODE` env var protects against nested launches: must be unset to inspect from inside claude (e.g. for `claude --help`).

**Surprise** (largest course-correction in the session): claude does **not** keep its session JSONL open in any inspectable file descriptor. `/proc/PID/fd/` showed only sockets, eventfds, io_urings, pipes; `fuser` on the JSONL paths returned nothing. The design therefore falls back to: list project-dir JSONLs (excluding `agent-*`), filter by mtime within the last 5 minutes, and if multiple candidates exist correlate process start times to the modification ordering.

---

## 4. The plan that was drafted

Saved to `~/.claude/plans/eventual-zooming-stallman.md` (10 024 chars). Title: *Plan: kitty-sessions — Save and Restore Kitty Terminal Sessions*. Architecturally a direct copy of `chrome-workspaces`: single Python script, two subcommands (`save` / `restore`), plus a systemd `.service` + `.timer` for periodic auto-save.

**Storage layout:**

```
~/.local/state/kitty-sessions/
  state.json
  scrollback/
    SESSION_WINDOW_PANE.txt
```

**Data sources (verbatim from plan):**

| Data needed | Source |
|---|---|
| Kitty OS windows + tabs + PIDs + command lines | `kitty @ ls` (remote control, JSON) |
| Which GNOME workspace each kitty window is on | D-Bus `org.gnome.Shell.Extensions.Windows` |
| tmux sessions, windows, panes, paths, commands | `tmux list-sessions/windows/panes -F` |
| What's running in each pane (ssh/mosh/claude) | `/proc/PID/children` + `/proc/PID/cmdline` |
| Claude session IDs for `--resume` | `~/.claude/projects/<encoded-cwd>/<UUID>.jsonl` |
| Pane scrollback content | `tmux capture-pane -S -10000 -p` |

**Save algorithm (7 steps):**
1. Glob kitty sockets, run `kitty @ --to SOCKET ls`, parse JSON.
2. D-Bus `List()` → filter `wm_class == kitty` → match to step-1 by title.
3. Enumerate tmux sessions/windows/panes via `-F`.
4. Per pane: walk `/proc` to find foreground leaf; classify into shell/ssh/mosh/claude.
5. For claude panes, resolve session UUID via the encoded project dir + 5-minute mtime heuristic.
6. For non-claude panes, capture scrollback to `SESSION_W_P.txt`.
7. Write `state.json` plus scrollback files.

**Restore algorithm:**
1. Load `state.json`; bail if missing.
2. For each saved tmux session: `tmux has-session -t S` → if exists, **skip the entire session** (don't clobber). Else `tmux new-session -d -s S -n FIRST -c PATH`, then `tmux new-window -t S:i -n NAME -c PATH` for the rest.
3. Per pane, by process type:
   - **shell** → startup command `cat ~/.local/state/kitty-sessions/scrollback/F.txt; exec bash -l` (cat output becomes scrollback, exec replaces cat with the interactive shell).
   - **claude** → `tmux send-keys 'claude --resume UUID' Enter` (fallback to `--continue`).
   - **ssh** / **mosh** → `tmux send-keys '<full saved argv>' Enter`.
4. Per kitty window: `kitty --detach tmux attach -t S`, poll D-Bus for the new window by title, `MoveToWorkspace(wid, ws)`.

**Files the plan calls for:**
- `~/local/tmux-save/kitty-sessions` (executable Python)
- `~/local/tmux-save/kitty-sessions-save.service` (systemd oneshot)
- `~/local/tmux-save/kitty-sessions-save.timer` (systemd, **2-minute** cadence)

**Verification checklist (5 steps):** save then inspect `state.json`; cross-check against `tmux list-windows -a` and `kitty @ ls`; `--dry-run` for restore; kill a tmux session and restore it; confirm `systemctl --user status kitty-sessions-save.timer`.

The plan also notes the `kitty.conf` change from §3 as the only host-side configuration required.

---

## 5. Decisions made via `AskUserQuestion`

A single batched question, three answers:

| Question | Options | Tim's answer |
|---|---|---|
| SSH restore granularity | (a) full `/proc/PID/cmdline`; (b) `ssh hostname` only | **Full command line** |
| Kitty remote control | (a) D-Bus + /proc only; (b) enable `kitty @` | **Enable remote control** |
| Auto-save interval | 2 min / 5 min / manual only | **2 minutes** |

These three answers are locked-in for any continuation.

---

## 6. Surprises and dead ends

- **Claude doesn't expose its session JSONL via FDs** — biggest course-correction; forced an mtime-based heuristic. (See §3.)
- **kitty remote control was off by default** — initially proposed working without it; user opted in.
- **`pane_current_command` is unreliable for nested children** — `bash → ssh …` reports as `bash`, making `/proc` walking mandatory.
- **claude's child tree goes deeper than one level** — `bash → claude → node → node`, requiring full recursion.
- A `Hook PreToolUse:Bash denied this tool` event mid-investigation blocked some `ls -laR` runs; worked around without impact on design.
- Two-claude-in-one-cwd disambiguation was **identified but not validated** — the bmc project had exactly this scenario live during the session.

---

## 7. End-of-session status

**Done:**
- Confirmed no off-the-shelf tool covers the full stack.
- Documented the chrome-workspaces architecture for reuse.
- Mapped every required data source to a concrete API/command.
- Resolved three explicit design choices via the user.
- Drafted the complete `kitty-sessions` plan.

**Deferred (everything else):**
- Plan execution: `ExitPlanMode` was *rejected* by the user. No implementation began. No file was created in the repo.
- The `kitty.conf` change was not made.
- No systemd units written.
- No `--dry-run` tested.
- The two-claudes-same-cwd disambiguation heuristic remained untested.

**Hand-off:** the plan at `~/.claude/plans/eventual-zooming-stallman.md` is the canonical artifact to pick up from. Tim's silent rejection of `ExitPlanMode` is the only signal about how to proceed; the next session would need to either revise scope or just start implementing.
