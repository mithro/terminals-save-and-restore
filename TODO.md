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

## Automation

- [ ] Systemd timer or cron job for periodic auto-save
- [ ] Save on shutdown/logout hook
- [ ] Backup rotation for saved states
