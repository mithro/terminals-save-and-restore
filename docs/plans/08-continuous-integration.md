# Plan 08 — Continuous Integration

**Status:** Pending. **Priority:** Medium — depends on Plan 02 landing a test suite first.

Covers the new *Continuous Integration* section of [TODO.md](../../TODO.md).

---

## 1. Motivation

There is currently no automated verification of any kind. Every check to date has
been a manual run on the developer's live machine, and the one piece of real
verification ever performed (counting saved panes against `tmux list-panes -a`)
immediately surfaced silent data loss — see the `save` pane-capture fix
(`0cd5aa5`, 2026-06-02) recorded in [`status.md`](../status.md). Bugs that a CI
run would have caught are reaching `main`.

Two distinct gaps:

1. **No CI for the unit suite.** Plan 02 produces `pytest` tests but nothing runs
   them automatically. Regressions in the helper logic (process-tree walking,
   claude UUID resolution, tmux parsing, pane-startup synthesis) can land unnoticed.
2. **No end-to-end coverage at all.** Plan 02 deliberately mocks the
   tmux/kitty/claude boundary and scopes real integration out, because such tests
   would mutate the developer's running desktop. That objection vanishes on a
   disposable CI runner under a virtual display — which is the *only* safe place
   to exercise the real save → restore round trip.

## 2. Scope

**In scope:**
- A GitHub Actions workflow that installs system + Python dependencies and runs
  the `pytest` suite (unit + mocked integration) on every push and pull request.
- A self-contained, destructive end-to-end integration test, runnable on a GitHub
  Actions Ubuntu runner under **Xvfb**, that:
  - launches **multiple kitty windows**,
  - each running **nested tmux** containing **ssh** (to localhost) and **claude**
    (stubbed) panes,
  - runs `kitty-sessions save`,
  - tears the whole environment down (kill kitty + tmux + sshd),
  - runs `kitty-sessions restore`,
  - and verifies the restored kitty windows / tmux sessions / windows / panes /
    working directories / running programs match the pre-save snapshot.

**Out of scope:**
- **GNOME workspace placement.** The workspace half of the tool relies on GNOME
  Shell + the `window-calls` extension, not just an X server. Bare Xvfb has no
  GNOME Shell, so workspace assignment cannot be exercised here — see §6. The
  integration test asserts the *terminal/program* round trip; workspace placement
  is verified separately (mocked D-Bus, or a dedicated GNOME-in-CI harness) or
  remains exercise-only.
- Real Anthropic `claude` CLI invocation (needs auth + network + cost) — a stub
  stands in; see §3.
- Multi-OS / multi-Python-version matrix (revisit once the suite is stable).

## 3. Approach

### 3a. Basic CI workflow (`.github/workflows/ci.yml`)

```yaml
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: sudo apt-get update && sudo apt-get install -y python3-gi gir1.2-glib-2.0 tmux
      - uses: actions/setup-python@v5      # but see interpreter note below
      - run: pip install -e .[test]
      - run: pytest -v
```

**Interpreter caveat (Bug A, session 2):** `python3-gi` is a system package not
visible to an isolated venv. The unit suite must either run under the system
`python3` (so `import gi` works) or treat `gi` as optional and skip the D-Bus
tests when it is absent. Decide in lockstep with Plan 02's interpreter decision
(§3 of Plan 02). Likely simplest: use the runner's system `python3` and
`pip install --user`, mirroring the "system python, not uv run" project rule.

### 3b. End-to-end integration test (`tests/e2e/test_full_roundtrip.py`)

Runs only when an opt-in marker / env var is set (e.g. `KS_E2E=1`), so it never
fires during a developer's normal `pytest` on their live desktop — it is
destructive by design and meant for the CI runner.

Environment brought up inside the test (or a shell harness it drives):

| Component | How |
|---|---|
| Virtual display | `Xvfb :99` + `DISPLAY=:99` (or the `GabrielBB/xvfb-action` wrapper) |
| kitty | apt install; config with `allow_remote_control socket-only` + `listen_on unix:/tmp/ks-e2e/kitty-{kitty_pid}`; launch ≥2 windows via `kitty -o ... --detach` |
| tmux | isolate on a dedicated socket (`tmux -L ks-e2e`) so it never touches a real session; create known sessions/windows/panes with deterministic cwds |
| ssh | `apt install openssh-server`; generate a throwaway keypair; add to `authorized_keys`; run `sshd` on a high port; open `ssh -p PORT localhost` inside a tmux pane |
| nested tmux | inside the ssh pane, start an inner `tmux` — exercises the tmux-over-ssh case (currently invisible to the outer save; see §6) |
| claude | a **stub** `claude` executable on `PATH` that (a) writes a `~/.claude/projects/<encoded-cwd>/<uuid>.jsonl` so `find_claude_session_id` resolves, and (b) blocks so it presents as a live foreground process; `--resume <uuid>` re-attaches to the same stub |

Round-trip assertions, comparing a structured snapshot taken **before** save
against the live state **after** restore:

- same set of tmux sessions, and per session the same window indices + names + cwds;
- every pane's classified program type matches (shell / ssh / mosh / claude);
- claude panes restore with the **same** session UUID (`claude --resume <uuid>`);
- ssh panes replay the saved command and reconnect;
- shell panes restore their scrollback content;
- (once Plan 06 lands) multi-pane windows restore all panes with the saved layout.

### 3c. Test data / determinism

Pin cwds, window names, and the stub's UUIDs to fixed values so assertions are
exact rather than fuzzy. Capture the pre-save snapshot with the same
introspection the tool uses (`tmux list-*`, `kitty @ ls`) to avoid baking
assumptions.

## 4. Tasks (mirrors TODO.md)

### Continuous Integration
- [ ] Add `.github/workflows/ci.yml` running the `pytest` suite on push + PR, with system deps (`python3-gi`, `gir1.2-glib-2.0`, `tmux`) installed
- [ ] Decide + document the CI interpreter strategy (system `python3` vs optional-`gi`), consistent with Plan 02 §3
- [ ] Build the self-contained Xvfb end-to-end harness (kitty ×N + nested tmux + ssh-to-localhost + claude stub)
- [ ] Write the `claude` stub (writes a resolvable `*.jsonl`, blocks as a live process, honours `--resume <uuid>`)
- [ ] Implement the save → teardown → restore → verify round-trip assertions
- [ ] Gate the e2e test behind an opt-in marker/env var so it only runs in CI, never on a developer's live desktop
- [ ] Add a separate CI job (or matrix entry) that runs the e2e test under Xvfb

## 5. Dependencies

- **Plan 02 (hard).** CI has nothing to run until the `pytest` suite and
  packaging exist. The basic-CI task should land immediately after Plan 02; the
  e2e harness can follow.
- **Plan 06 (soft).** The multi-pane / layout restore assertions in the e2e test
  only become meaningful once Plan 06 makes `restore` recreate all panes.
- **Host (CI):** Ubuntu runner with `kitty`, `tmux`, `openssh-server`, `xvfb`,
  `python3-gi`.

## 6. Open design questions

- **GNOME workspace placement in CI.** Bare Xvfb gives no GNOME Shell, so the
  D-Bus `window-calls` path can't run. Options: (a) leave workspace placement
  exercise-only and assert just the terminal/program round trip; (b) stand up a
  headless GNOME Shell session in CI (heavy, historically flaky); (c) provide a
  mock D-Bus service implementing the `org.gnome.Shell.Extensions.Windows`
  interface and assert the tool *calls* `MoveToWorkspace` correctly without a
  real compositor. (c) is the most promising and dovetails with Plan 06's
  "graceful degradation when D-Bus is unavailable" work.
- **Nested tmux-over-ssh.** Session 1 noted the inner tmux is invisible to the
  outer save. Should the e2e test assert the *current* (lossy) behaviour as a
  documented limitation, or is restoring nested tmux in scope for Plan 05 (SSH
  deep support) first? Decide before writing the nested-tmux assertions.
- **kitty under Xvfb.** Confirm kitty's GPU/GL requirements are satisfiable on a
  headless runner (software rendering / `LIBGL_ALWAYS_SOFTWARE=1`), or whether a
  different terminal-launch strategy is needed for the kitty-window assertions.
- **Flakiness budget.** The tool already polls for windows to appear; the e2e
  test must use condition-based waiting (not fixed sleeps) to stay reliable on
  variable-speed runners.

## 7. Acceptance criteria

- A green GitHub Actions run on push/PR that installs dependencies and runs the
  full `pytest` unit + mocked-integration suite.
- A CI job that brings up Xvfb, launches multiple kitty windows with nested
  tmux + ssh + stubbed claude, performs a real save → teardown → restore, and
  asserts the restored terminal/program state matches the pre-save snapshot.
- The e2e test is opt-in (does not run during a plain local `pytest`).
- The status of GNOME workspace placement under CI is explicitly resolved (one of
  the §6 options chosen and documented), not silently assumed covered.
