# Plan 06 — Restore Completeness and Reliability

**Status:** Pending. **Priority:** Medium-High — the gap between "v1 works for the common case" and "I trust this in production".

Covers the *Restore Completeness* and *Reliability* sections of [TODO.md](../../TODO.md), plus the deferred two-claudes-in-one-cwd disambiguation from [session 1](../sessions/01-2026-02-17-design-research.md#6-surprises-and-dead-ends).

---

## 1. Motivation

Today's restore is **first-pane-only** and **error-fragile**:

- A tmux window can have splits (multiple panes). The save captures the layout string and pane data for every pane, but `cmd_restore` only restarts pane index 0 of each window. Splits silently disappear on restore.
- Window geometry (size/position) is collected but never applied — kitty windows go to the right *workspace* but their size/position is whatever the WM hands out.
- D-Bus calls fail unhelpfully on Wayland-only / non-GNOME systems. Stale kitty sockets (from crashed kitties) cause `kitty @ ls` failures during save.
- Two claude processes in the same cwd → the mtime heuristic in `find_claude_session_id` returns the most-recently-modified file, which may be the wrong one.
- No schema validation: a corrupt `state.json` or future-schema version produces unhelpful Python tracebacks instead of a clear error.

## 2. Scope

**In scope:**
- Multi-pane layout restore (apply the saved tmux layout string).
- Restore additional panes beyond the first (recreate splits with the correct cwds and process types).
- Apply window geometry on restore (size + position, not just workspace).
- Graceful degradation when D-Bus is unavailable, kitty is not running, or sockets are stale.
- Schema validation at the load boundary, with version compatibility checks (ties to plan 04).
- A reliable claude session-ID disambiguator for the two-claudes-in-one-cwd case.

**Out of scope:**
- Tracking layout changes mid-session (only the saved snapshot's layout is applied).
- Cross-monitor placement nuances beyond what `MoveToWorkspace` already supports.

## 3. Approach

### Multi-pane layout restore

`tmux` exposes the layout string as part of `list-windows -F '#{window_layout}'`. To re-apply it: after creating all panes for a window (via `tmux split-window -t S:W -c PATH` for each non-zero pane), run `tmux select-layout -t S:W "<layout-string>"`. The order matters: panes must exist before the layout is applied.

Pseudo-code for restore-window-with-splits:

```python
# Pane 0 created during new-window
pane_0 = ...
for pane in window.panes[1:]:
    tmux("split-window", "-t", f"{S}:{W}", "-c", pane.cwd)
    # tmux assigns the new pane an index automatically
for pane in window.panes:
    cmd = build_pane_startup_command(pane)
    tmux("send-keys", "-t", f"{S}:{W}.{pane.idx}", cmd, "Enter")
tmux("select-layout", "-t", f"{S}:{W}", window.layout)
```

This deliberately doesn't try to be clever about layout deltas — fully recreate, then snap.

### Window geometry

Kitty `@ ls` returns each OS-window's `geometry`. After `kitty --detach tmux attach …` and the workspace move, we can resize via `wmctrl -i -r WID -e 0,X,Y,W,H` *or* via the GNOME Shell extension's `ResizeWindow` if the `window-calls` extension supports it (check at runtime; fall back to `wmctrl` otherwise). Add a `--no-geometry` flag for users who want only workspace placement.

### D-Bus / kitty unavailability

Three failure modes:

1. **D-Bus not available** (Wayland-only, non-GNOME, headless, Sway): `get_bus()` raises. Catch at the layer boundary — log a clear warning, skip workspace restoration, continue with tmux-level work.
2. **No `window-calls` extension installed**: `dbus_list_windows` returns garbage / errors. Detect on `List()` failure; same warning + skip.
3. **Stale kitty sockets**: `find_kitty_sockets()` returns paths whose backing kitty process is dead. `kitty @ --to SOCKET ls` hangs or errors. Detect by `os.stat(socket).st_ctime` vs. `pgrep kitty`; remove or skip the stale socket.

Common pattern: each "external dependency" call site goes through a thin wrapper that turns specific failures into a structured warning record on the snapshot, rather than aborting the whole save.

### Schema validation

At `state.json` (or DB) load time:

- Confirm `schema_version` field is present and ≤ the version this code understands.
- Confirm required top-level keys (`saved_at`, `kitty_windows`, `tmux_sessions`).
- For each tmux session: required keys (`name`, `windows`).
- For each pane: `process.type` is in `{shell, claude, ssh, mosh}`.

Mismatch → raise a `StateValidationError` with the offending path (`tmux_sessions[2].windows[1].panes[0].process.type: expected str, got None`). Do *not* silently fix.

### Claude UUID disambiguator

Today `find_claude_session_id(project_path)` returns the most-recently-modified `*.jsonl` from the project dir (excluding `agent-*.jsonl`), preferring files modified < 5 minutes ago.

In the two-claudes-in-one-cwd case, mtime ordering may be wrong. Fix:

- At save time, capture the *claude PID's start time* (`/proc/PID/stat` field 22 — the `starttime` clock-tick). Pass the PID to the resolver.
- The resolver lists all candidate JSONLs, reads the *first line of each* (which contains the session UUID *and* the start time of the conversation in metadata).
- Match the PID's start time to the JSONL with the closest `created_at` field. If multiple JSONLs match within 1 second, fall back to "most-recently-modified" with a logged warning.

The first-line read is cheap (~1 KB per file) and avoids reading the whole conversation.

### Un-matched kitty windows

Today windows that don't carry a tmux session (e.g. ad-hoc kitty windows running interactive shells) are recorded but their cwds and contents aren't restored. Two options:

A. Treat them as a degenerate "kitty without tmux" pane — capture cwd via `kitty @ ls`, replay via `kitty --detach -d CWD`.
B. Mark them as `unsupported` and skip on restore.

Recommendation: A, since `kitty @ ls` already gives us cwd. Implementation is small.

## 4. Tasks (mirrors TODO.md)

### Restore Completeness
- [ ] Implement multi-pane creation (`tmux split-window` per non-zero pane).
- [ ] Apply saved `window_layout` via `tmux select-layout`.
- [ ] Restore window geometry (size + position) via `wmctrl` or D-Bus `ResizeWindow`, with a `--no-geometry` flag.

### Reliability
- [ ] Handle kitty windows not matched to any tmux session (option A above).
- [ ] Better error handling when D-Bus is unavailable — wrap each call site, downgrade to a logged warning.
- [ ] Detect & remove stale kitty sockets.
- [ ] Schema validation at load — enforce required keys and type constraints; reject newer-than-supported schema versions.

### Disambiguator (carry-over from session 1)
- [ ] Capture claude PID's `starttime` at save.
- [ ] Cross-reference with JSONL metadata to choose the right UUID when multiple candidates exist.
- [ ] Log a warning when the heuristic falls back to mtime ordering.

## 5. Dependencies

- **Soft:** plan 02 (test infra). The multi-pane integration test is the natural verification for layout restore.
- **Soft:** plan 04 (storage) — schema validation overlaps with the DB schema-version check; do them together.
- **Soft:** plan 03 (modular layers). Without modular layers, the D-Bus wrapper has to live as branching inside `kitty_helpers.py`; with modular layers, the kitty layer can simply declare `check_available()` and skip itself.
- **Host:** `wmctrl` (X11) or D-Bus `ResizeWindow` for geometry restore.

## 6. Open design questions

- **Do we apply geometry on top of the workspace move, or interleave?** Recommendation: workspace first (so the window lands on the right monitor), then geometry. Some compositors snap geometry to the workspace's output rectangle.
- **What if a saved layout string is invalid (e.g. dimensions don't fit the current viewport)?** `tmux select-layout` is forgiving — it'll snap to the closest valid layout. Trust it.
- **How aggressive should stale-socket cleanup be?** Recommendation: don't delete the socket file (other tooling may be using it); just skip it for this save. A separate `kitty-sessions doctor` command could clean up.
- **Schema validator: jsonschema vs hand-rolled?** For 5-6 required-key checks, hand-rolled is plenty. Avoid the dependency.

## 7. Acceptance criteria

- A tmux session with a window containing 4 panes (split horizontally + vertically) round-trips through save → `restore --dry-run` → live restore, ending with the same layout.
- Window geometry (within ~10 px tolerance) is preserved across restore on a GNOME-Wayland host.
- Saving on a non-GNOME host produces a warning but completes successfully (state contains kitty + tmux but no workspace assignments).
- A corrupt `state.json` is rejected at load time with a clear error path.
- The two-claudes-in-one-cwd test case (two claude processes started 30 s apart in the same cwd) restores the correct UUID into each pane.
