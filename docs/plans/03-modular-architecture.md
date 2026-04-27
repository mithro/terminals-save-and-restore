# Plan 03 — Modular Architecture Refactor

**Status:** Pending. **Priority:** High — this is the structural change that unlocks plans 05 and 07's most ambitious items.

Covers the *Modular Architecture* section of [TODO.md](../../TODO.md). Originated as one of the three explicit user-supplied additions in [session 3, turn 2](../sessions/03-2026-03-12-publication.md#1-the-users-prompts-verbatim).

---

## 1. Motivation

The current 947-line script does *one thing*: capture-and-restore the **full stack** (kitty + tmux + claude + ssh). That's the use case the user originally asked for, but in practice the underlying capabilities are independently useful:

- *"I just want to save my tmux sessions across reboots"* — needs tmux + cwd + (optionally) scrollback. Doesn't care about kitty or GNOME.
- *"I want to find which claude session is running in this pane"* — needs only the `/proc` walk + `~/.claude/projects/` UUID resolution.
- *"I'm on a non-GNOME desktop and just want kitty layout"* — needs kitty `@ ls` but not D-Bus or `window-calls`.
- *"I'm on a server with no kitty"* — needs only the tmux + claude + ssh detection.

Today every one of those needs requires running the whole script and ignoring the output it doesn't care about. There's also an environment-fragility problem: if D-Bus or kitty `@` is unavailable the script can fail in surprising places. Splitting the layers makes "use one piece without the others" the default.

User's exact phrasing (session 3, turn 2):

> Have a structure which allows just using just claude save/restore, or just tmux save/restore, or the tmux save/restore with the claude save/restore, or the kitty save/restore.

## 2. Scope

**In scope — four composable layers, each independently usable:**

1. **`claude` layer** — detect a claude-code process under a given pane PID; resolve its session UUID; produce a `claude --resume <UUID>` invocation. No tmux / kitty / D-Bus dependency.
2. **`tmux` layer** — capture and restore tmux sessions, windows, panes (cwds, layouts, names), scrollback. No kitty / D-Bus / claude dependency. Knows nothing about the *contents* of panes beyond their commands and scrollback.
3. **`tmux + claude` layer** — composes layers 1 and 2: tmux save/restore where claude panes are restored via `claude --resume` instead of raw command replay.
4. **`kitty` layer** — capture and restore kitty windows, GNOME workspace assignments, kitty-to-tmux session attribution. Composes with layer 3 to deliver today's full-stack behaviour.

**Out of scope:**
- Network protocols / inter-process composition. The "layers" are Python modules, not RPC services.
- Backwards-incompatible changes to the existing `kitty-sessions` CLI — it must continue to behave like today.

## 3. Approach

### Layer module shape

```
src/terminals_save_and_restore/
  cli.py
  layers/
    __init__.py
    claude.py       # ClaudeLayer.detect(pane_pid) -> ClaudePaneInfo | None
                    #              .resume_command(info) -> list[str]
    tmux.py         # TmuxLayer.save() -> TmuxState
                    #            .restore(state, *, dry_run, on_pane_command_for=None)
                    #            .capture_scrollback(target) -> Path
    tmux_claude.py  # composes TmuxLayer + ClaudeLayer
    kitty.py        # KittyLayer.save() -> KittyState  (incl. workspace via D-Bus)
                    #            .restore(state, sessions_by_kitty_window, *, dry_run)
```

Each layer:
- Has a `save()` method returning a typed state object (e.g. `TmuxState`, `KittyState`, `ClaudePaneInfo`).
- Has a `restore(state, *, dry_run)` method consuming exactly the same shape.
- Declares its environment requirements via a `check_available()` classmethod that returns `True/False/error-message`.

Composition (e.g. tmux + claude) happens by *injecting* the inner layer's hooks. For example `TmuxLayer.restore(...)` accepts an optional `on_pane_command_for` callback; `TmuxClaudeLayer.restore(...)` passes a callback that consults `ClaudeLayer.detect()` to upgrade `claude` panes to `--resume` form.

### CLI

Each layer also gets a sub-sub-command for direct use:

```
kitty-sessions claude save --pane-pid=12345
kitty-sessions tmux save
kitty-sessions tmux restore --dry-run
kitty-sessions tmux+claude save
kitty-sessions kitty save
kitty-sessions kitty restore        # composes everything (today's behaviour)
```

The bare `save` / `restore` invocations remain as aliases for `kitty save` / `kitty restore` so today's UX is unchanged.

### State files per layer

Each layer can opt to maintain its own state file under `STATE_DIR/<layer>/...`. By default the top-level `kitty save` writes a single composite `state.json` (today's behaviour). Direct layer use (`tmux save`) writes only that layer's slice.

### Backward compatibility

- The current `state.json` schema must still be readable by the new code (both for opportunistic users and for plan 04's migration).
- Anyone calling the script today as `kitty-sessions save` and `kitty-sessions restore` keeps that exact UX.

## 4. Tasks

- [ ] Define typed state objects (`@dataclass`) for `TmuxState`, `KittyState`, `ClaudePaneInfo` (and any composites).
- [ ] Extract `claude` layer (current `encode_claude_project_dir`, `find_claude_session_id`, plus pane-PID-driven detection logic from `classify_process`).
- [ ] Extract `tmux` layer (current `get_tmux_sessions/windows/panes`, `capture_scrollback`, `_create_tmux_session/window`, `_build_pane_startup_command`).
- [ ] Build `tmux + claude` composite via `on_pane_command_for` injection.
- [ ] Extract `kitty` layer (D-Bus helpers, `find_kitty_sockets`, `kitty_ls`, `match_kitty_to_workspaces`, `_launch_kitty_on_workspace`).
- [ ] Wire CLI sub-sub-commands.
- [ ] `check_available()` for each layer + clear error messages when a layer is invoked in an environment that doesn't support it.
- [ ] Update README with the new sub-commands and a "use just X" example for each layer.

## 5. Dependencies

- **Hard:** Plan 02 (packaging + tests). Refactoring without tests is unsafe — all three bugs from session 2 were caught only by manual visual inspection. The unit-test scaffolding from plan 02 is a prerequisite.
- **Soft:** This plan should land *before* plan 05 (SSH deep support) lands its host of new features. Ideally SSH gets its own layer too.

## 6. Open design questions

- **Should there be an `ssh` layer too?** It's slimmer than the others (current ssh handling is just "save argv, replay it"). But plan 05's roadmap includes connection-detail capture, tunnel detection, agent-forwarding state — that's enough surface area to justify a layer. Recommendation: yes, add `layers/ssh.py` as part of this plan even though plan 05 will fill it out.
- **Naming:** the user wrote "claude / tmux / tmux+claude / kitty". Should the public sub-command be `tmux+claude` (with a literal plus in the CLI), or `tmux-claude`, or just inferred (every `tmux save` automatically composes claude if available)? Recommendation: rather than a literal sub-sub-command, make composition implicit — `kitty-sessions tmux save` composes claude detection by default, with `--no-claude` to opt out. This matches how `chrome-workspaces` mostly Just Works.
- **State-file location for direct layer use** — do per-layer states share a directory (`STATE_DIR/tmux/state.json`, `STATE_DIR/kitty/state.json`) or a flat namespace (`STATE_DIR/tmux-state.json`)? Recommendation: per-layer subdirs to keep paths predictable.
- **Layer instantiation:** instances vs. module-level singletons? Recommendation: instances, so tests can inject fakes via `__init__` parameters.

## 7. Acceptance criteria

- All four layer modules exist with documented public APIs.
- The bare CLI (`kitty-sessions save` / `restore`) behaves exactly like today.
- Each of `kitty-sessions tmux save`, `kitty-sessions claude save --pane-pid=N`, `kitty-sessions kitty save` runs in isolation and writes a layer-specific state file.
- The integration test from plan 02 is extended to round-trip each layer separately.
- README has "use just X" recipes for each layer.
- The 947-line `kitty-sessions` script no longer exists at the repo root; the entry-point comes from the package.
