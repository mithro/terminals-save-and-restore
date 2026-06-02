# TODO

## Project Structure

- [ ] Add `pyproject.toml` with project metadata and dependencies
- [ ] Restructure into a Python package (`src/` layout or flat package)
- [ ] Add entry point so `kitty-sessions` is installable via `pip install`
- [ ] Add CLAUDE.md with project-specific instructions

## Testing

- [ ] Add test infrastructure (pytest, fixtures)
- [ ] Unit tests for process tree walking (`get_children`, `get_cmdline`, `find_foreground_process`)
- [ ] Unit tests for process classification (`classify_process`)
- [ ] Unit tests for Claude session ID detection (`encode_claude_project_dir`, `find_claude_session_id`)
- [ ] Unit tests for tmux data parsing (window/pane list parsing)
- [ ] Unit tests for kitty-to-tmux session matching
- [ ] Unit tests for pane startup command building (`_build_pane_startup_command`)
- [ ] Integration tests for save/restore round-trip (with mocked tmux/kitty)

## Restore Completeness

- [ ] Restore multi-pane layouts (layout string is saved but not applied during restore)
- [ ] Handle additional panes beyond the first in each window
- [ ] Restore window geometry (size/position) not just workspace

## Reliability

- [ ] Handle kitty windows not matched to any tmux session
- [ ] Better error handling when D-Bus is unavailable (e.g. Wayland-only, non-GNOME)
- [ ] Handle stale kitty sockets
- [ ] Validate saved state before restore (schema version, required fields)

## Storage

- [ ] Store all terminal session information in a SQLite database so that history is preserved, rather than overwriting a single JSON file each time

## Modular Architecture

- [ ] Restructure into composable layers so each component can be used independently:
  - Claude save/restore (detect and resume Claude Code sessions)
  - tmux save/restore (sessions, windows, panes, layouts, working directories)
  - tmux + Claude save/restore (tmux with Claude session detection)
  - kitty save/restore (kitty windows, workspace assignments, with tmux + Claude)
- [ ] Each layer should work standalone or be composed with others

## SSH Support

- [ ] Expand SSH session handling beyond simple command replay
- [ ] Save SSH connection details (host, port, user, identity file, proxy jumps)
- [ ] Detect and restore SSH tunnels/port forwards
- [ ] Handle SSH agent forwarding state
- [ ] Support restoring nested tmux-over-SSH sessions

## Automation

- [ ] Systemd timer or cron job for periodic auto-save
- [ ] Save on shutdown/logout hook
- [ ] Backup rotation for saved states

## Continuous Integration

- [ ] Set up GitHub Actions to run the test suite on every push and pull request (install system deps incl. `python3-gi` and `tmux`, `pip install -e .`, run `pytest`). See [Plan 08](docs/plans/08-continuous-integration.md).
- [ ] Build a full self-contained end-to-end integration test that runs on GitHub Actions inside a real **headless GNOME Shell session** (Wayland, via Mutter's native headless backend with a virtual monitor; `window-calls` extension live): launch multiple kitty windows on distinct GNOME workspaces, each running nested tmux with ssh and claude (stubbed) sessions, run `save`, tear the terminal environment down, run `restore`, and verify the restored kitty/tmux/pane/program state **and each window's workspace assignment** match the pre-save snapshot. See [Plan 08](docs/plans/08-continuous-integration.md).
