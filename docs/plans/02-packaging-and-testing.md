# Plan 02 — Packaging and Testing

**Status:** Pending. **Priority:** High — almost every other plan is easier with this in place.

Covers the *Project Structure* and *Testing* sections of [TODO.md](../../TODO.md).

---

## 1. Motivation

Today the project ships as a single 947-line script committed at the repo root. There is:
- No `pyproject.toml`, no entry-point, no installable package.
- No tests of any kind — the only verifications are the manual `--dry-run` runs from session 2.
- No `CLAUDE.md` to capture project conventions for future Claude sessions.

This is fine for a one-shot prototype but actively obstructs every other plan: a refactor (plan 03) needs tests to be safe, schema migration (plan 04) needs schema-versioning tests, multi-pane work (plan 06) needs an integration harness.

## 2. Scope

**In scope:**
- `pyproject.toml` with project metadata, dependencies, and a `kitty-sessions` console-script entry point.
- Package layout (the script's 26 module-level functions split into a real Python package).
- pytest infrastructure: `conftest.py`, fixtures, `pytest` config in `pyproject.toml`.
- Unit tests covering every named helper currently called out in TODO.md's Testing section.
- One save/restore round-trip integration test using subprocess mocks for tmux/kitty.
- A project-level `CLAUDE.md` with conventions (Python style, test commands, header for using `python3` not `uv run`, etc.).
- CI is **out of scope** for this plan but likely a near-future follow-up.

**Out of scope:**
- Distribution to PyPI (depends on stable feature set; revisit after plan 03).
- Type-checking infrastructure (mypy/pyright) — possible follow-up.

## 3. Approach

### Package layout (proposal)

```
src/
  terminals_save_and_restore/
    __init__.py
    cli.py                  # main(), arg parsing
    save.py                 # cmd_save()
    restore.py              # cmd_restore() + _build_pane_startup_command et al.
    state.py                # paths, state.json read/write, schema constants
    procs/
      __init__.py
      tree.py               # get_children, get_cmdline, get_comm, find_foreground_process
      classify.py           # classify_process, INTERESTING constant
    claude/
      __init__.py
      session_ids.py        # encode_claude_project_dir, find_claude_session_id
    tmux_helpers.py         # get_tmux_sessions/windows/panes, capture_scrollback, _create_*
    kitty_helpers.py        # find_kitty_sockets, kitty_ls, find_tmux_session_for_kitty_window
    dbus_helpers.py         # get_bus, dbus_list_windows, dbus_move_to_workspace, get_kitty_dbus_windows
tests/
  conftest.py
  unit/
    test_procs_tree.py
    test_procs_classify.py
    test_claude_session_ids.py
    test_tmux_parsing.py
    test_kitty_matching.py
    test_pane_startup_command.py
  integration/
    test_save_restore_roundtrip.py
```

Note: this layout deliberately **anticipates** plan 03 (modular layers). The `claude/`, `tmux_helpers.py`, `kitty_helpers.py` split is the seed of the composable-layers shape.

### Entry point

```toml
[project.scripts]
kitty-sessions = "terminals_save_and_restore.cli:main"
```

This preserves the current invocation (`kitty-sessions save` / `restore`). Once installed (`pip install -e .`), users get the same UX with no script-path-on-PATH gymnastics.

### Python interpreter constraint

`python3-gi` is **not visible to `uv run`** (Bug A from session 2). Two options:

A. Document the requirement that `kitty-sessions` must be invoked via system Python (status quo).
B. Make `gi` an optional dependency and graceful-degrade when running without GNOME (D-Bus features become no-ops).

Pick A initially — it matches the existing CLAUDE.md conventions and keeps the code simple. B is cleaner long-term but blocked on Plan 03's modularisation (the kitty/D-Bus layer needs to be optional before D-Bus can be optional).

### Test strategy

- **Unit tests** mock at the subprocess boundary: `subprocess.check_output` for tmux/kitty, file-system fixtures for `/proc` (use `pytest`'s `tmp_path` to build fake `/proc/PID/cmdline` files), real D-Bus where possible / mocked otherwise.
- **Integration test** spins up a real tmux server in a `pytest` fixture (using `tmux -L test-socket` to isolate from the user's tmux), creates a known session, calls `cmd_save`, asserts state.json shape, then calls `cmd_restore --dry-run` and asserts the synthesized commands.
- Real kitty / D-Bus / claude integration is **out of scope** for the test suite — that's exercise-only territory because it modifies the user's running environment.

## 4. Tasks (mirrors TODO.md)

### Project Structure
- [ ] Create `pyproject.toml` with metadata + dependencies (`python3-gi` declared as a system dependency in README, not a wheel)
- [ ] Move script content into `src/terminals_save_and_restore/` per layout above
- [ ] Add `kitty-sessions` console-script entry point
- [ ] Add `CLAUDE.md` with project conventions (Python via system interpreter, test commands, branch-protection notes)

### Testing
- [ ] Add pytest infrastructure (`conftest.py`, fixtures for fake `/proc`, fake `state.json`, `tmux -L` socket fixture)
- [ ] Unit tests: `get_children`, `get_cmdline`, `find_foreground_process`
- [ ] Unit tests: `classify_process` (covers the `INTERESTING` constant + node/claude descent)
- [ ] Unit tests: `encode_claude_project_dir`, `find_claude_session_id`
- [ ] Unit tests: tmux list parsers (`get_tmux_sessions/windows/panes`)
- [ ] Unit tests: `find_tmux_session_for_kitty_window`, `match_kitty_to_workspaces`
- [ ] Unit tests: `_build_pane_startup_command` (covers shell+scrollback-replay, claude-with-UUID, claude-fallback-to-continue, ssh, mosh)
- [ ] Integration test: save + `restore --dry-run` round-trip with mocked tmux/kitty

## 5. Dependencies

- **No upstream plan.** This is the foundation everything else builds on.
- **Downstream:** plans 03, 04, 06 should *not* land before this plan does (they'll be unsafe without the test harness).
- **Host:** `python3-gi`, `tmux` (for integration tests). `kitty` not required for the test suite.

## 6. Open design questions

- **src-layout vs flat package?** Going with `src/` because it forces editable installs to be explicit (avoids accidentally importing the un-installed copy from the repo root).
- **Where do the per-pane integration test fixtures live?** Option: a `tests/data/` directory of canned `state.json` blobs covering each process type. Decide while writing the integration test.
- **Should the CLI module be ergonomic enough to call programmatically (`from terminals_save_and_restore import save_state`)?** Probably yes once plan 03 lands, but leave for now.
- **Pre-commit hooks** (ruff, black, mypy)? Out of scope for this plan; revisit when CI is added.

## 7. Acceptance criteria

- `pip install -e .` succeeds in a clean venv (and the `kitty-sessions` entry point appears on `PATH`).
- `pytest` runs cleanly with no expected failures.
- The unit tests cover ≥ 80 % of lines in the helper modules (procs, claude, tmux_helpers, kitty_helpers).
- The integration test shows a save → `restore --dry-run` round-trip producing the expected `tmux send-keys` invocations.
- A `CLAUDE.md` exists at the repo root capturing the "system python, not uv run" convention and the test commands.
