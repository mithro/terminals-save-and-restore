# terminals-save-and-restore

Save and restore terminal sessions including kitty windows, tmux sessions, Claude Code sessions, and SSH connections.

After a system restart or crash, this tool restores your full terminal workspace:
- Kitty windows placed on the correct GNOME workspaces
- tmux sessions with all windows, panes, and working directories
- Running programs (Claude Code with `--resume`, SSH, mosh) restarted
- Scrollback content preserved for plain shell panes

## Requirements

- Python 3.11+
- kitty terminal with remote control enabled (`allow_remote_control socket-only`)
- tmux
- GNOME Shell with the [window-calls](https://extensions.gnome.org/extension/4724/window-calls/) extension
- `python3-gi` (GObject Introspection)

## Usage

```bash
# Save current state
kitty-sessions save

# Restore saved state
kitty-sessions restore

# Preview what restore would do
kitty-sessions restore --dry-run
```

## License

Apache License 2.0 - see [LICENSE](LICENSE) for details.
