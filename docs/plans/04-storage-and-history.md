# Plan 04 — Storage and History (JSON → SQLite)

**Status:** Pending. **Priority:** Medium — improves debuggability and unlocks rotation, but the existing JSON works for the live-restore use case.

Covers the *Storage* section of [TODO.md](../../TODO.md), plus the schema-versioning item under *Reliability* and the rotation item under *Automation*. Originated as one of the three explicit user-supplied additions in [session 3, turn 2](../sessions/03-2026-03-12-publication.md#1-the-users-prompts-verbatim).

---

## 1. Motivation

Today every save **overwrites** `~/.local/state/kitty-sessions/state.json` (and clears `scrollback/`). That has three downsides:

1. **No history.** The previous session is gone the moment a fresh save runs. A reboot followed by an unintended save (e.g. by the planned 2-minute auto-save timer in plan 07) destroys the very state we wanted to restore.
2. **No diffability.** "What changed in my workspace overnight?" requires manual snapshotting.
3. **No schema versioning.** If the schema evolves (which it will, when plan 03 lands), reading old state files becomes brittle.

User's exact phrasing (session 3, turn 2):

> Store all the terminal session information in a sqlite database so that history is preserved rather than a json file.

## 2. Scope

**In scope:**
- A SQLite database at `~/.local/state/kitty-sessions/history.db` (or `XDG_STATE_HOME` equivalent).
- Schema for kitty windows, tmux sessions, tmux windows, tmux panes, processes, scrollback blobs, and *snapshots* (each save = one snapshot row).
- Read-current-state and read-by-snapshot-id APIs that produce the same in-memory shape that today's `state.json` produces, so the restore path is unchanged.
- A migration tool that reads existing `state.json` + `scrollback/` and seeds the DB.
- Snapshot retention policy hooks (count-based and/or age-based) ready to be driven by plan 07.
- Schema version stored in the DB; load-time validation per the *Reliability → schema validation* TODO item.

**Out of scope:**
- Cross-host sync (the DB is local-only).
- Compression of scrollback BLOBs (consider later if size becomes a problem).
- Read-only export to JSON for human inspection — possible follow-up via `kitty-sessions history dump --snapshot=N`.

## 3. Approach

### Schema (initial)

```sql
PRAGMA application_id = 0x6B697474;  -- 'kitt' magic
PRAGMA user_version = 1;             -- schema version

CREATE TABLE snapshots (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    saved_at    TEXT NOT NULL,        -- ISO 8601 UTC
    note        TEXT                  -- optional user-supplied label
);

CREATE TABLE kitty_windows (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    snapshot_id     INTEGER NOT NULL REFERENCES snapshots(id) ON DELETE CASCADE,
    title           TEXT,
    workspace       INTEGER,
    geometry_x      INTEGER,
    geometry_y      INTEGER,
    geometry_w      INTEGER,
    geometry_h      INTEGER,
    tmux_session    TEXT
);

CREATE TABLE tmux_sessions (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    snapshot_id     INTEGER NOT NULL REFERENCES snapshots(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    attached        INTEGER NOT NULL DEFAULT 0
);

CREATE TABLE tmux_windows (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    session_id      INTEGER NOT NULL REFERENCES tmux_sessions(id) ON DELETE CASCADE,
    idx             INTEGER NOT NULL,
    name            TEXT,
    layout          TEXT          -- raw tmux layout string
);

CREATE TABLE tmux_panes (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    window_id       INTEGER NOT NULL REFERENCES tmux_windows(id) ON DELETE CASCADE,
    idx             INTEGER NOT NULL,
    cwd             TEXT,
    process_type    TEXT NOT NULL,    -- shell|claude|ssh|mosh
    full_command    TEXT,             -- JSON-encoded argv array (NULL for shell/claude)
    claude_session_id TEXT,
    scrollback      BLOB              -- gzip'd UTF-8; NULL for non-shell
);

CREATE INDEX idx_snap_time ON snapshots (saved_at);
CREATE INDEX idx_pane_session ON tmux_panes (window_id, idx);
```

`PRAGMA user_version` is the schema version — incremented on each migration. Application code reads `user_version` at open time and refuses to open if the version is newer than it understands.

### Why scrollback as BLOBs (not files)

Today scrollback lives in `SESSION_W_P.txt` files. Moving them into the DB:
- Removes the orphan-file problem when a snapshot is deleted (foreign-key cascade does the cleanup).
- Makes "snapshot N's scrollback for pane X" trivially queryable.
- gzip'd UTF-8 is roughly 1/10 the size of the raw text in practice.

The only downside is that the OS no longer mmaps the files — but scrollback is small (10k lines × ~80 chars = 800 KB max per pane, much smaller compressed) and is read once at restore.

### API surface

```python
class HistoryStore:
    def __init__(self, db_path: Path): ...
    def begin_snapshot(self, note: str | None = None) -> SnapshotId: ...
    def write_kitty_window(self, snap: SnapshotId, window: KittyWindow): ...
    def write_tmux_session(self, snap: SnapshotId, session: TmuxSession) -> SessionId: ...
    def write_tmux_window(self, session: SessionId, window: TmuxWindow) -> WindowId: ...
    def write_tmux_pane(self, window: WindowId, pane: TmuxPane): ...
    def commit_snapshot(self, snap: SnapshotId): ...

    def latest_snapshot(self) -> Snapshot | None: ...
    def get_snapshot(self, snap_id: int) -> Snapshot: ...
    def list_snapshots(self, *, limit: int = 50) -> list[SnapshotMeta]: ...
    def prune_snapshots(self, *, keep_count: int | None, keep_within: timedelta | None): ...
```

The save/restore code paths in plan 03 hand state objects to `HistoryStore` instead of writing JSON directly.

### Compatibility shim

`kitty-sessions save` accepts `--legacy-json` to write the old `state.json` format alongside the DB row, for any external tooling depending on it. Default `False` — once the DB is the source of truth, JSON becomes opt-in legacy.

`kitty-sessions restore` reads from the latest snapshot by default; `--snapshot=N` selects an older one; `--from-json=PATH` keeps a file-based path for emergency recovery.

### Migration

A one-shot `kitty-sessions history import-legacy` command reads `state.json` + `scrollback/` and inserts a single snapshot. Idempotent — refuses to re-import if any snapshot already exists, unless `--force` is passed.

### Retention

`HistoryStore.prune_snapshots(keep_count=K, keep_within=T)` deletes everything older than `T` *and* outside the most-recent K. Plan 07's auto-save invokes this after each save; bare CLI use leaves the DB untouched.

## 4. Tasks

- [ ] Add `sqlite3` import + DB-init code (table creation + `user_version=1`).
- [ ] Implement `HistoryStore` per the API above.
- [ ] Migrate `cmd_save` to write via `HistoryStore`.
- [ ] Migrate `cmd_restore` to read the latest (or `--snapshot=N`) snapshot.
- [ ] Implement `kitty-sessions history list / show / prune / import-legacy` sub-commands.
- [ ] Schema-version check on open + clear error message when newer-than-supported.
- [ ] Optionally: keep writing `state.json` under `--legacy-json`.
- [ ] Tests (per plan 02) — round-trip insert + read; gzip vs raw scrollback equivalence; prune semantics.
- [ ] Document in README how to access history (`kitty-sessions history list`).

## 5. Dependencies

- **Soft:** plan 02 (test infra) makes this much safer to land.
- **Soft:** plan 03 (modular layers) — if SQLite handling lives at the `state.py` layer rather than spread through every layer, the layers stay storage-agnostic and the test mocks don't need to mock SQLite.
- **Host:** Python's stdlib `sqlite3` module — no new system dependency.

## 6. Open design questions

- **One DB per layer or one DB total?** Recommendation: one DB total. Cross-layer queries ("which kitty window held tmux session `ha` at snapshot N") need the joins.
- **Default retention policy?** Recommendation: keep last 50 snapshots OR last 30 days, whichever is larger. Configurable via `~/.config/kitty-sessions/config.toml` once such a file exists.
- **`note` column on `snapshots`** — useful for manually labelled "before-major-refactor" markers. Wire `kitty-sessions save --note=...` from day one.
- **What happens when restore is called against a partially-failed snapshot?** Recommendation: snapshots are atomic — write everything in a transaction, commit at the very end. A partial save means the snapshot row is never inserted.
- **JSON-export is reasonable for `kitty-sessions history show --json` but the inverse import-from-JSON-snapshot is harder; don't build the inverse until someone asks.

## 7. Acceptance criteria

- A clean install can create the DB, take a snapshot, list snapshots, restore from the latest, and prune.
- `kitty-sessions history import-legacy` correctly seeds the DB from the existing `state.json` + `scrollback/` files.
- The integration test from plan 02 is extended to verify save → DB → restore round-trip.
- Schema-version checks reject DBs from a newer version with a helpful message.
- The pre-existing JSON-using behaviour continues to work behind `--legacy-json` for one release cycle, then is removed.
