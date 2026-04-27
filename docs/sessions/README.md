# Session History

This directory contains comprehensive summaries of every Claude Code session that worked on the `terminals-save-and-restore` project.

Each summary is self-contained — you should not need to open the underlying transcript to understand what happened in a session.

| # | Date | Phase | Outcome |
|---|---|---|---|
| 1 | 2026-02-17 | [Design and research](01-2026-02-17-design-research.md) | Plan drafted (saved to `~/.claude/plans/eventual-zooming-stallman.md`); `ExitPlanMode` rejected; **no code written**. |
| 2 | 2026-02-18 | [Implementation](02-2026-02-18-implementation.md) | Entire 947-line `kitty-sessions` script written in a single `Write` call. 3 bugs found + fixed; `save` exercised against real state; `restore` only via `--dry-run`. **Systemd units and live restore test deferred.** |
| 3 | 2026-03-12 / 13 | [Publication](03-2026-03-12-publication.md) | Public repo `mithro/terminals-save-and-restore` created with 5 single-purpose commits + tag `v0.0`. Repo settings hardened; security audit clean. **No source changes.** |

## What is *not* in this directory

This is the chronicle of *what happened* — for *what is planned next*, see `docs/plans/`. For *what's done vs. planned today*, see `docs/status.md`.

## Source transcripts

All three transcripts live in `~/.config/superpowers/conversation-archive/-home-tim-local-tmux-save/`:

```
199311ea-dfe7-4230-9320-55495b2cfd00.jsonl   # session 1
59a69efa-4d9d-4874-a7f6-2dd8deaee609.jsonl   # session 2
9daf26fa-3d8a-4882-a4d4-2fbdb9ac2efa.jsonl   # session 3
```

You can re-load any of them in Claude Code with `claude --resume <session-id>`.

(Other UUID-named files in the same archive directory are summarisation sub-runs the episodic-memory plugin produced on 2026-03-12; only the three above are real work sessions.)
