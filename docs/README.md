# Documentation

This directory captures the design history, the forward roadmap, and the current status of `terminals-save-and-restore`.

## Structure

```
docs/
├── README.md              ← you are here
├── status.md              ← single-page "what's done vs. what's planned" view
├── sessions/              ← chronological session-by-session work history
│   ├── README.md
│   ├── 01-2026-02-17-design-research.md
│   ├── 02-2026-02-18-implementation.md
│   └── 03-2026-03-12-publication.md
└── plans/                 ← forward-looking implementation plans
    ├── README.md
    ├── 01-original-design.md           (closed — historical reference)
    ├── 02-packaging-and-testing.md
    ├── 03-modular-architecture.md
    ├── 04-storage-and-history.md
    ├── 05-ssh-deep-support.md
    ├── 06-restore-and-reliability.md
    └── 07-automation.md
```

## How to use this directory

- **New to the project?** Start with [the top-level README](../README.md), then [`docs/status.md`](status.md) for an at-a-glance picture, then drill into any plan that interests you.
- **Picking up where a prior session left off?** Start with [`docs/sessions/README.md`](sessions/README.md) for the chronology, then pick the plan(s) you want to advance.
- **Looking for the "spec" of how the v1 script works?** [`docs/plans/01-original-design.md`](plans/01-original-design.md) is the canonical specification of current behaviour.
- **Wondering whether a TODO item has been done?** [`docs/status.md`](status.md) has the item-by-item table.

## Conventions

- Sessions docs are append-only — once a session has happened, its summary is a historical record. Don't rewrite history; add a new session doc if a new session occurs.
- Plans are living documents. Update them as scope clarifies; don't fork "v2" copies.
- `status.md` follows reality. Changes there reflect changes in the source tree, not the other way around.
- Dates are ISO 8601 (`YYYY-MM-DD`), per the user's global instructions.
