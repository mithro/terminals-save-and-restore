# Plan 07 — Automation (auto-save, save-on-shutdown, retention)

**Status:** Pending. **Priority:** High *eventually* — without this the tool requires manual `kitty-sessions save` runs, defeating most of the use case.

Covers the *Automation* section of [TODO.md](../../TODO.md), plus the systemd `.service` + `.timer` files that were specified in plan 01 but **never written** in [session 2](../sessions/02-2026-02-18-implementation.md#8-end-of-session-status).

---

## 1. Motivation

Today the only way to capture state is to type `kitty-sessions save` by hand. Two failure modes:

1. **Crash before next manual save.** Anything since the last save is lost. The whole point of the tool is to survive crashes — but only the user's pre-crash discipline determines how much state survives.
2. **Cognitive load.** Every change to the workspace (new tmux window, new ssh, claude session start/end) is a save the user has to remember to make.

The original plan (session 1) called for a 2-minute systemd timer modelled on `chrome-workspaces`. It was the *fourth* of five tasks in session 2 — and the session was interrupted before it was implemented. So this plan is a mix of "finishing what was deferred" plus the broader automation work.

## 2. Scope

**In scope:**
- A systemd user `.service` + `.timer` for periodic auto-save (2-minute cadence, per the locked-in decision from session 1).
- A user-installable target so a fresh checkout can `make install-systemd` (or equivalent) and start auto-saving.
- A logout / shutdown hook that takes one final snapshot before the session ends.
- Backup rotation for saved states (count-based + age-based, driven by plan 04's `HistoryStore.prune_snapshots`).
- A "save under load" guard so concurrent saves can't race — flock-based.

**Out of scope:**
- Cron alternatives beyond systemd (cron is technically supported by `crontab -e`, document it as an option).
- Save-on-tmux-event (e.g. via `tmux pipe-pane` triggers). Possible follow-up; complex to get right.
- Save-on-claude-session-start/end. Possible follow-up via Claude Code hook system.

## 3. Approach

### Systemd units

Two files under the project's `systemd/` directory (or wherever packaging puts them):

```ini
# kitty-sessions-save.service
[Unit]
Description=Save kitty / tmux / claude session state
After=graphical-session.target
PartOf=graphical-session.target

[Service]
Type=oneshot
ExecStart=%h/.local/bin/kitty-sessions save
Nice=10
IOSchedulingClass=best-effort
IOSchedulingPriority=7
```

```ini
# kitty-sessions-save.timer
[Unit]
Description=Periodic kitty-sessions save
PartOf=graphical-session.target

[Timer]
OnBootSec=5min
OnUnitActiveSec=2min
AccuracySec=30s
Persistent=false

[Install]
WantedBy=graphical-session.target
```

User installation:

```bash
# Install
mkdir -p ~/.config/systemd/user/
cp systemd/kitty-sessions-save.{service,timer} ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now kitty-sessions-save.timer

# Verify
systemctl --user list-timers kitty-sessions-save.timer
journalctl --user -u kitty-sessions-save.service -n 50
```

`PartOf=graphical-session.target` ensures the timer stops cleanly on logout (no daemons hanging around past the session).

### Save-on-shutdown / logout

Two flavours:

- **Logout hook** via `~/.config/systemd/user/kitty-sessions-shutdown.service`:

```ini
[Unit]
Description=Final save on shutdown
DefaultDependencies=no
Before=shutdown.target exit.target
RefuseManualStart=true

[Service]
Type=oneshot
ExecStop=%h/.local/bin/kitty-sessions save --note=shutdown
RemainAfterExit=yes
TimeoutStopSec=15

[Install]
WantedBy=shutdown.target
```

- **GNOME-specific:** also wire up via `gnome-session` if a hook point exists; otherwise rely on the systemd shutdown service.

Both pathways feed into the same `kitty-sessions save` command, distinguished only by the `--note` (`periodic` / `shutdown` / `manual`).

### Concurrency guard

`kitty-sessions save` acquires a `fcntl.flock` on `STATE_DIR/save.lock` before doing any work. If the lock is already held: print a one-line warning ("another save in progress, skipping") and exit 0 (so the systemd timer doesn't accumulate failures). Holders write their PID into the lock file for diagnostics.

### Retention

Plan 04's `HistoryStore.prune_snapshots(keep_count, keep_within)` is the engine. The auto-save service runs:

```
kitty-sessions save --note=periodic
kitty-sessions history prune --keep-count=200 --keep-within=14d
```

Run together, with the second invocation guarded by the same flock so they don't trip each other.

`kitty-sessions doctor` (proposed in plan 06) reports current snapshot count + DB size + oldest snapshot age, so the user can sanity-check the retention policy.

## 4. Tasks (mirrors TODO.md + deferred-from-session-2)

- [ ] Write `systemd/kitty-sessions-save.service` (deferred from session 2).
- [ ] Write `systemd/kitty-sessions-save.timer` (deferred from session 2).
- [ ] Write `systemd/kitty-sessions-shutdown.service`.
- [ ] Add a `make install-systemd` target (or equivalent in `pyproject.toml`'s post-install) that drops the units in `~/.config/systemd/user/`.
- [ ] Add `flock`-based concurrency guard to `cmd_save`.
- [ ] Add `kitty-sessions history prune` sub-command (depends on plan 04).
- [ ] Document the install + verify sequence in README.
- [ ] Update README's "Requirements" with `systemd --user` (already implicit on most modern Linux systems).
- [ ] Tests: integration test for the flock guard (two concurrent `cmd_save` invocations: one succeeds, the other prints the skip-message).

## 5. Dependencies

- **Hard:** Plan 04 (history storage). Without it, "rotation" is just deleting old `state.json` files and the timer over-writes the only snapshot every 2 minutes — making the timer **actively harmful** to the recovery use case. Don't enable the timer until plan 04 ships.
- **Soft:** Plan 02 (packaging). Once `kitty-sessions` is on `PATH` via `pip install`, the systemd units don't need to assume `~/.local/bin/kitty-sessions` — they can rely on whatever pip puts there.
- **Host:** `systemd --user` (standard on modern Linux desktops).

## 6. Open design questions

- **Should the timer wait for the desktop session to be fully up before starting?** `OnBootSec=5min` gives the user time to log in and unlock. Tune later if 5 min feels too long.
- **What's the right default retention?** Recommendation: keep 200 snapshots OR 14 days, whichever is larger. With 2-min cadence, 200 snapshots = ~6.7 hours of history. Tune via config file once plan 04 ships.
- **Inhibitor logic for laptops on battery?** Not needed at first — saves are cheap (single-digit MB to read /proc, write to SQLite).
- **What if the user is in the middle of a tmux pane resize when the auto-save fires?** No effect — `tmux list-panes -F '#{window_layout}'` returns the current snapshot regardless of in-flight UI gestures.
- **Should logout/shutdown saves also prune?** Recommendation: yes, after the save completes. A clean shutdown is a good time to compact.

## 7. Acceptance criteria

- `systemctl --user enable --now kitty-sessions-save.timer` succeeds on a fresh install.
- `journalctl --user -u kitty-sessions-save.service` shows successful runs every 2 minutes.
- A simulated crash between auto-saves loses ≤ 2 minutes of state.
- A clean logout produces a final snapshot annotated `--note=shutdown`.
- Two concurrent `kitty-sessions save` invocations don't corrupt the DB; the second prints the skip-message.
- After 24 hours of operation, the snapshot count stays within the configured retention bounds.
