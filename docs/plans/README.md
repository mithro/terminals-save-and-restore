# Plans

This directory holds the **planning documents** for `terminals-save-and-restore`. Where [`docs/sessions/`](../sessions/) records *what happened*, this directory records *what's intended* — both the historical v1 design and the forward roadmap.

Each plan focuses on one coherent body of work. Plans cite the specific [`TODO.md`](../../TODO.md) items they cover so it's easy to track progress.

## Index

| # | Plan | Status | Dependencies |
|---|---|---|---|
| 1 | [Original kitty-sessions design (v1)](01-original-design.md) | **Done** (historical reference) | — |
| 2 | [Packaging and testing](02-packaging-and-testing.md) | Pending | — |
| 3 | [Modular architecture refactor](03-modular-architecture.md) | Pending | depends on 2 (test infra) |
| 4 | [Storage and history (JSON → SQLite)](04-storage-and-history.md) | Pending | recommended after 2 (schema tests) |
| 5 | [SSH deep support](05-ssh-deep-support.md) | Pending | independent — easier after 3 (modular SSH layer) |
| 6 | [Restore completeness and reliability](06-restore-and-reliability.md) | Pending | partially blocked on 4 (schema validation tied to SQLite migration) |
| 7 | [Automation (auto-save, save-on-shutdown, rotation)](07-automation.md) | Pending | needs 4 (rotation only makes sense with history-aware storage) |
| 8 | [Continuous integration (CI + headless-GNOME Wayland e2e test)](08-continuous-integration.md) | Pending | needs 2 (a test suite to run); e2e assertions soft-depend on 6 |

## How the plans map to TODO.md sections

| TODO.md section | Plan |
|---|---|
| Project Structure (4 items) | 02 |
| Testing (8 items) | 02 |
| Restore Completeness (3 items) | 06 |
| Reliability (4 items) | 06 |
| Storage (1 item) | 04 |
| Modular Architecture (1 composite) | 03 |
| SSH Support (5 items) | 05 |
| Automation (3 items) | 07 |
| Continuous Integration (2 items) | 08 |

Two items are *not* in TODO.md but are explicit deferred-from-session-2 work: the systemd `.service` + `.timer` files (covered in plan 07) and a live (non-`--dry-run`) end-to-end restore test (covered in plan 02 under integration testing).

## Format

Every plan in this directory follows the same skeleton:

1. **Motivation** — why this work; what problem it solves; what's painful today.
2. **Scope** — explicit in-scope and out-of-scope bullets.
3. **Approach** — the key technical direction.
4. **Tasks** — checklist mirroring TODO.md items, with rationale.
5. **Dependencies** — on other plans, on host environment, on user decisions.
6. **Open design questions** — things that need a decision before serious work begins.
7. **Acceptance criteria** — observable outcomes that say "this plan is done."

Plans are living documents. Update them as you learn more — don't fork "v2" copies.
