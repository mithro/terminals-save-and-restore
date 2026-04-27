# Plan 05 — SSH Deep Support

**Status:** Pending. **Priority:** Medium — current SSH support works for the common case; expansion is quality-of-life.

Covers the *SSH Support* section of [TODO.md](../../TODO.md). Originated as one of the three explicit user-supplied additions in [session 3, turn 2](../sessions/03-2026-03-12-publication.md#1-the-users-prompts-verbatim).

---

## 1. Motivation

Today SSH panes save the **full `/proc/PID/cmdline`** as an argv array and restore by replaying it via `tmux send-keys`. This works for the common case (`ssh -A -t host`) but doesn't capture or restore:

- **Tunnels / port forwards** (`-L`, `-R`, `-D`). The argv has them, but a restore that replays the same `-L 5432:localhost:5432` will fail if the local port is busy. There's no concept of "preserve forwarding intent, but adapt".
- **Agent-forwarding state.** `-A` is in the argv but a fresh ssh restart on a different terminal may not have access to the right `SSH_AUTH_SOCK`.
- **Nested tmux-over-SSH.** If the saved process tree was `bash → ssh → bash → tmux`, the inner tmux is invisible to the outer save: only the outermost ssh argv is captured. On restore, the inner tmux comes up empty.
- **ControlMaster / multiplexing.** Tim's setup uses `kssh` wrappers that create `[mux]` ControlMaster processes under `/run/user/1000/kssh-*`. Their argv is captured but the mux process *itself* isn't a target of restore — the restored ssh re-uses or re-creates its own.

User's exact phrasing (session 3, turn 2):

> Expand to support ssh

…with the followup TODO items spelling out the five sub-features.

## 2. Scope

**In scope:**
- Structured capture of SSH connection details (host, port, user, identity file, proxy jumps, forwarded ports) instead of/alongside raw argv.
- Detection of SSH tunnels & port forwards.
- Capture of agent-forwarding state and a graceful fallback when `SSH_AUTH_SOCK` is missing on restore.
- Detection of nested tmux-over-SSH, with a strategy doc for how to restore them.
- ControlMaster / `kssh` awareness so we don't fight the user's tooling.

**Out of scope:**
- Re-implementing ssh client config parsing (we lean on argv + `~/.ssh/config` rather than reimplementing it).
- Mosh-specific extensions (today mosh is just "save & replay" — leave that until requested).

## 3. Approach

### Structured ssh-pane state

Instead of (or in addition to) `full_command: [...argv]`, capture:

```python
@dataclass
class SshPaneInfo:
    host: str                       # 'host.example.com' or alias
    user: str | None = None         # parsed from -l, "user@host", or config
    port: int | None = None
    identity_file: Path | None = None  # -i path
    proxy_jumps: list[str] = []        # -J alias list
    local_forwards: list[PortFwd] = []   # -L
    remote_forwards: list[PortFwd] = []  # -R
    dynamic_forwards: list[PortFwd] = [] # -D
    agent_forwarding: bool = False  # -A
    pty_request: bool = False       # -t / -tt
    extra_args: list[str] = []      # anything we didn't parse
    raw_argv: list[str]             # always preserved as a fall-through
    control_master: bool = False    # -o ControlMaster=auto detected
```

`raw_argv` is always preserved so if the structured capture misses something, restore can fall back to it.

### Parser

A new helper `parse_ssh_argv(argv) -> SshPaneInfo` takes the captured argv and produces the structured form. Implementation: walk the argv recognizing the common flags; anything unrecognised goes into `extra_args`.

### Restore logic

`SshPaneInfo.to_command()` rebuilds an argv. By default it produces the structured form (so config-file changes since save are picked up). With `--exact-replay`, it returns `raw_argv` verbatim.

For the troublesome cases:

- **Local-port-busy on restore.** Add `--ssh-port-conflict={fail|skip|auto-pick}` flag (default `fail`). `auto-pick` substitutes a free port and prints a warning.
- **Agent forwarding without SSH_AUTH_SOCK.** Detect at restore time; warn and drop `-A` rather than fail.
- **Nested tmux-over-SSH.** Out of automatic scope. Document a manual recipe in README: run `kitty-sessions save` *inside* the remote tmux too, then restore the outer pane and shell into it before running an inner restore.
- **ControlMaster.** Don't try to restore the mux process itself. `kssh` and friends will recreate it on demand.

### Detection of nested tmux

The `/proc` walk can in principle descend through `ssh`'s pty chain, but the *remote* tmux runs in a different machine — we cannot save its state from this side. The detection is informative only: mark `nested_tmux: True` on the pane state and document the manual workflow.

## 4. Tasks (mirrors TODO.md)

- [ ] Implement `parse_ssh_argv(argv) -> SshPaneInfo`.
- [ ] Update `classify_process` to populate `SshPaneInfo` for `ssh` panes (keep `mosh` on the simple path).
- [ ] Update state schema (per plan 04) with the structured columns.
- [ ] Update `_build_pane_startup_command` to consume `SshPaneInfo.to_command()` with the conflict-handling flags.
- [ ] Detect `nested_tmux` via `/proc` walk through ssh's children (server-side process tree only — pure detection, no restoration).
- [ ] Detect `ControlMaster` usage — recognise `[mux]` entries and `-o ControlMaster=…` flags. Don't try to restore them.
- [ ] Detect agent-forwarding state at restore time; warn if `SSH_AUTH_SOCK` unset but argv has `-A`.
- [ ] Document the manual nested-tmux-over-SSH recipe in README.
- [ ] Tests for argv parsing covering the common forms (`ssh user@host`, `ssh -p 2222 -L 5432:localhost:5432 host`, `ssh -J jumphost target`, etc.).

## 5. Dependencies

- **Soft:** plan 03 — easier if there's a dedicated `layers/ssh.py` module to host this code.
- **Soft:** plan 04 — the structured fields fit cleanly into a SQL schema.
- **Host:** OpenSSH client (no new system dependency).

## 6. Open design questions

- **Should we parse `~/.ssh/config` to enrich `SshPaneInfo`?** Probably not — the argv plus the live config-at-restore-time is enough.
- **Multiple-forwarding lists could include identical port pairs (e.g. user explicitly typed `-L 5432:localhost:5432` twice).** Recommendation: dedupe at parse, warn on conflict.
- **How verbose should the auto-pick warning be?** "Local port 5432 in use; binding 50000 instead." is enough; no need for a full restore-summary log.
- **Should `mosh` get the same structured treatment?** Recommendation: deferred. Today `mosh-client` panes are a tiny minority and the simple replay works. Re-evaluate after this plan ships.

## 7. Acceptance criteria

- `parse_ssh_argv` round-trips: `parse_ssh_argv(argv).to_command()` is equivalent to the input for the common forms.
- `SshPaneInfo` is captured for every `ssh` pane in the integration test from plan 02.
- A test covering `auto-pick` port conflict resolution passes.
- Manual nested-tmux-over-SSH recipe is documented in README.
- ControlMaster `[mux]` processes are visible in capture metadata but are not restore targets.
