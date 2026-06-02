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
   disposable CI runner — which is the *only* safe place to exercise the real
   save → restore round trip, **including GNOME workspace placement**. Rather than
   a bare X server (which can't run the `window-calls` D-Bus path), the harness
   stands up a real GNOME Shell session on Xvfb so the workspace half of the tool
   — its whole reason for existing over plain tmux-resurrect — is verified too.

## 2. Scope

**In scope:**
- A GitHub Actions workflow that installs system + Python dependencies and runs
  the `pytest` suite (unit + mocked integration) on every push and pull request.
- A self-contained, destructive end-to-end integration test, runnable on a GitHub
  Actions Ubuntu runner inside **a real GNOME Shell session running on Xvfb**
  (X11 mode, with the `window-calls` extension installed and enabled), that:
  - launches **multiple kitty windows** placed on **different GNOME workspaces**,
  - each running **nested tmux** containing **ssh** (to localhost) and **claude**
    (stubbed) panes,
  - runs `kitty-sessions save`,
  - tears the terminal environment down (kill kitty + tmux + sshd) while leaving
    the GNOME session + session D-Bus bus running,
  - runs `kitty-sessions restore`,
  - and verifies the restored kitty windows / tmux sessions / windows / panes /
    working directories / running programs **and their GNOME workspace
    assignments** match the pre-save snapshot.

**Out of scope:**
- **Wayland.** GNOME Shell must run in **X11 mode** to live on Xvfb; the
  Wayland session path is not exercised. (The tool's D-Bus interface is
  display-server-agnostic, so this is a harness limitation, not a coverage gap in
  the workspace logic itself.)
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

Environment brought up inside the test (or a shell harness it drives). The order
matters: the virtual display and the GNOME session must come up first so kitty
windows have a real compositor to be placed by.

| Component | How |
|---|---|
| Virtual display | `Xvfb :99 -screen 0 1920x1080x24` + `DISPLAY=:99`. Give it enough virtual resolution to hold windows across multiple workspaces. |
| Session bus | `dbus-run-session` (or a started `dbus-daemon --session`) wraps the whole harness so the GNOME session and the tool share one session bus. |
| GNOME session | a real `gnome-shell` in **X11 mode** on the Xvfb display (the project's D-Bus workspace path needs GNOME Shell, not just an X server). Configure ≥4 fixed workspaces (`org.gnome.mutter dynamic-workspaces false` + `org.gnome.desktop.wm.preferences num-workspaces`). Wait on the `org.gnome.Shell` bus name before proceeding. |
| window-calls extension | install into `~/.local/share/gnome-shell/extensions/`, enable via `gnome-extensions enable`, then wait until `org.gnome.Shell.Extensions.Windows` answers `List()` — this is the exact interface the tool drives. |
| kitty | apt install; config with `allow_remote_control socket-only` + `listen_on unix:/tmp/ks-e2e/kitty-{kitty_pid}`; launch ≥2 windows via `kitty -o ... --detach`, then move each to a known workspace via the same D-Bus `MoveToWorkspace` the tool uses (establishes the pre-save ground truth). |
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
- **each restored kitty window lands on the same GNOME workspace it was saved
  from** (queried back via the `window-calls` `List()` D-Bus call);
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
- [ ] Build the GNOME-on-Xvfb session harness: `Xvfb` + `dbus-run-session` + `gnome-shell` (X11) with fixed workspaces, install + enable the `window-calls` extension, and a readiness gate that waits until `org.gnome.Shell.Extensions.Windows.List()` answers
- [ ] Build the self-contained end-to-end terminal harness on top of it (kitty ×N placed on distinct workspaces + nested tmux + ssh-to-localhost + claude stub)
- [ ] Write the `claude` stub (writes a resolvable `*.jsonl`, blocks as a live process, honours `--resume <uuid>`)
- [ ] Implement the save → teardown → restore → verify round-trip assertions, **including workspace placement** (query `List()` and compare each window's workspace to the saved value)
- [ ] Gate the e2e test behind an opt-in marker/env var so it only runs in CI, never on a developer's live desktop
- [ ] Add a separate CI job (or matrix entry) that runs the e2e test inside the GNOME-on-Xvfb session

## 5. Dependencies

- **Plan 02 (hard).** CI has nothing to run until the `pytest` suite and
  packaging exist. The basic-CI task should land immediately after Plan 02; the
  e2e harness can follow.
- **Plan 06 (soft).** The multi-pane / layout restore assertions in the e2e test
  only become meaningful once Plan 06 makes `restore` recreate all panes.
- **Host (CI):** Ubuntu runner with `kitty`, `tmux`, `openssh-server`, `xvfb`,
  `python3-gi`, plus the GNOME session pieces: `gnome-shell`, `gnome-session`,
  `dbus-x11`/`dbus-run-session`, `gnome-shell-extensions` (+ `gnome-extensions`
  CLI), and the `window-calls` extension fetched and installed.

## 6. Open design questions

- **GNOME workspace placement in CI — DECIDED (2026-06-02).** Run a real
  GNOME Shell session on Xvfb (option (b) from the earlier draft) rather than a
  bare X server or a mocked D-Bus service. Rationale: workspace placement is the
  tool's distinguishing feature over plain tmux-resurrect, so the e2e test must
  exercise the genuine `window-calls` `MoveToWorkspace`/`List` path end to end,
  not a stand-in. The residual sub-questions this opens:
  - **GNOME version / launch mechanism.** Which Ubuntu-runner GNOME, and
    `gnome-shell --x11` vs a full `gnome-session` under `dbus-run-session`?
    Newer GNOME makes the X11 session awkward; pin a known-good runner image or a
    container (e.g. a GNOME-on-X11 docker image) if the bare runner fights back.
  - **Readiness, not sleeps.** Gate every step on an observable condition
    (`org.gnome.Shell` bus name present; extension `List()` answering; kitty
    window visible in `List()`) — never fixed delays — or the job will flake.
  - **Extension provenance.** Vendor a pinned copy of `window-calls` in the repo
    vs fetching at CI time; vendoring is reproducible and avoids a network/EGO
    dependency in the test.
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
- A CI job that brings up a real GNOME Shell session on Xvfb with the
  `window-calls` extension live, launches multiple kitty windows on distinct
  workspaces with nested tmux + ssh + stubbed claude, performs a real
  save → teardown → restore, and asserts the restored terminal/program state
  **and each window's GNOME workspace assignment** match the pre-save snapshot.
- The e2e test is opt-in (does not run during a plain local `pytest`).
- The harness gates on observable readiness conditions (bus names, `List()`
  responses), not fixed sleeps, so the workspace assertions are reliable.
