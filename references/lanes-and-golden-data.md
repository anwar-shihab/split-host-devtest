# Lanes and golden data

This reference explains why test benches are organised as long-lived lanes cloned from one golden copy of the base data, and how to run that model safely. Names are placeholders: DEV_SERVER (editing, builds, orchestration), TEST_DEVICE (all bench and UI tests), BASE_ENV (the source-of-truth environment), LANE (one long-lived test bench), `<app>` and `<site>` (the application and its tenant).

## 1. Why disposable per-job benches are slow

A disposable bench is created, used once, and destroyed for every job. Its cost is dominated by setup, not by the test itself. Break every job into timed phases before optimising:

| Phase | Typical share | Notes |
|---|---|---|
| Container/pod start | small | Image already present; seconds |
| Database restore from a dump | largest | Scales with dump size; index rebuilds dominate |
| Site/app creation | medium | Often overwritten by the restore, so the work is wasted |
| Migrations and cache warm-up | medium | Skipped when the schema is unchanged |
| App server boot | small | Seconds |
| Browser start and test run | variable | The only phase that is actually "the test" |

The usual finding: restore plus wasted setup can consume about half of each job, while code and result transfer is seconds. Move the data-dependent work out of the per-job path into a rare step, and make the per-job path a copy. Measure with per-phase timestamps first.

## 2. Golden copy lifecycle

The golden copy is a clean, migrated, hardened database datadir kept on TEST_DEVICE. It is the only place the large dump is restored.

**Build (once per refresh):**

1. Stop any DB process using the golden datadir; start a private DB server on it.
2. Restore the dump with bulk-load settings: relaxed flush and durability settings, larger buffers, and binary logging off, for the duration of the restore only. Restore the original settings afterwards.
3. Run the app's migrations (schema and patch steps) against the restored data.
4. Harden (mute outgoing mail, pause schedulers, blank third-party credentials, set the host name to the lane URL).
5. Set the test admin password. This must come **after** the restore, because the restore overwrites credentials.
6. Shut the DB server down cleanly so the datadir is crash-consistent with no recovery needed.
7. Write a manifest next to the datadir: fingerprint, build time, DB version, app commit, migration level.
8. Atomically rename the new golden into place, then delete the superseded one.

**Retention:** keep only the latest golden. It is a working copy, not a backup.

**Fingerprint options** (used to decide whether golden is stale):

| Option | Pros | Cons |
|---|---|---|
| Hash of the dump file | Exact | Streams the whole dump; slow |
| max(modified) over key tables | Cheap; catches most edits | Misses deletes and non-timestamped edits |
| Row counts per key table | Very cheap | Misses in-place edits; can collide |
| Data-file update time | No query cost | Changes on maintenance too; coarse |

Recommended: row counts plus max-modified over key tables for the routine check; the full dump hash belongs to the rebuild. Store the fingerprint in the manifest and every test report.

## 3. Golden refresh when BASE_ENV changes

- Run the cheap fingerprint check against BASE_ENV at every lane-up.
- If it differs, rebuild golden (section 2) in a separate directory, then swap it in. Lanes already running keep their old data until they are reset.
- Provide a manual trigger for an immediate refresh.
- A failed rebuild leaves the old golden in place; it never leaves a half-restored golden.

## 4. Per-lane copy

Each running lane needs its own DB server, and two DB servers cannot share one datadir. Choose:

- **Plain copy (`cp` of the clean-shutdown datadir):** always works; costs disk and seconds. The default.
- **Reflink copy** (`cp --reflink=auto` on btrfs/XFS): near-instant and safe, because blocks are shared until written. Prefer it when the device filesystem supports it.
- **Overlay mount** (copy-on-write layer per lane): cheap to create, but InnoDB-style engines copy a whole tablespace or log file up on its first write, and startup already writes some. Write-heavy tests approach the cost of a plain copy. Some kernels also have direct-I/O issues on overlayfs, so verify the DB's flush method works. Use only after verifying that the golden layer stays read-only, the lane DB starts cleanly, and reset discards the upper layer.

Copy only from a cleanly stopped golden.

## 5. Lane lifecycle

A lane is a long-lived bench tied to one feature or fix branch: one container (DB, cache, app) plus its volumes, with a distinct label and kind.

**Identity:** a counter per lane kind and an ID pattern such as `lane-<kind>-<n>`. Label every resource (container, volumes, logs, artifacts) with the lane ID. Orphan sweeps and short job TTLs must skip labelled lane resources.

**TTL:** idle TTL of 24 hours or less. Renewal is explicit (`renew`), so abandoned lanes expire instead of holding RAM.

**Verbs:** `lane-up`, `sync`, `test`, `reset`, `renew`, `lane-down`.

**Reset** is a copy of golden back into the lane's datadir (seconds), not a re-restore.

### State diagram

```
                 lane-up (golden fingerprint checked)
   (absent) ---------------------------------------> PROVISIONING
                                                         |
                                             copy golden, start DB
                                                         v
                  sync (changed files)               READY <----------------+
        +------------------------------------------- |  ^                    |
        v                                            |  |                    |
     SYNCED ---- test ----> TESTED ----- reset ------+  |                    |
                              |                         |                    |
                              +-------- renew ---------+ (TTL extended)     |
                                                                             |
   any state --- sync/test/migrate fails ---> BROKEN ---- reset ------------+
   any state --- lane-down or idle TTL -----> STOPPING ---> REMOVED
```

Rules: `reset` works from READY, TESTED and BROKEN; `lane-down` works from any state and is the only path to REMOVED.

## 6. Code sync and reload rules

Code moves from DEV_SERVER through the same upload path used for pack shipping. Do not add a second sync tool.

| Change | Action on the lane |
|---|---|
| Interpreted source with an auto-reloading dev server | Sync files only; the reloader picks them up. Do not add a process supervisor unless measured as necessary |
| Interpreted source with no reloader | Restart the app process |
| Schema or migration files changed | Run migrations via exec, then restart the app |
| Background worker code | Restart the worker |
| Frontend source | Build on DEV_SERVER with the pinned recipe, then ship the built output directory; do not build on TEST_DEVICE |
| Dependency lockfile changed | Rebuild the dependency layer; never install with an unpinned resolver |
| Config or environment file | Refuse development env files; ship only the explicit test env file |

Record commit, frontend bundle hash and migration level in lane state after every sync.

## 7. Capacity planning on a RAM-limited device

Plan from pilot measurements, not spec sheets. Per-lane memory:

- `idle_lane` = resident memory of DB + cache + app with the lane READY.
- `browser` = resident memory of one browser runner while a test is active (commonly 0.5 to 1 GB; count it per concurrent test, not per lane).

Constraints, with headroom of about 20 percent kept free for the OS and page cache:

```
reserve     = OS + dispatcher + golden restore headroom
usable      = 0.80 * total_RAM - reserve
N_lanes     <= floor((usable - K_browsers * browser) / idle_lane)
K_browsers  <= concurrent tests you actually plan to run
```

Disk: `N_lanes * datadir_size + golden_size + artifact_budget` must stay under about 70 percent of free space, and the golden rebuild needs one extra datadir of headroom while it runs.

Worked example, hypothetical numbers only (the same example is used in architecture.md and sizing-and-performance.md): a 16 GB device, 3 GB reserve, 2.5 GB per idle lane (planning range 2.5 to 3 GB for a large stateful app with a 512 MB to 1 GB DB buffer pool), 1 GB per browser, 2 concurrent browsers. usable = 0.8 x 16 - 3 = 9.8 GB; minus 2 GB for browsers = 7.8 GB; N_lanes <= floor(7.8 / 2.5) = 3. Pilot one lane and measure before choosing N; the numbers above are a shape, not a target.

## 8. Teardown policy

| Item | Agent action |
|---|---|
| Lanes created through the dispatcher, past TTL or after an explicit `lane-down` request | Remove without asking; post a one-line note |
| Lane data, logs and artifacts belonging to a removed lane | Remove without asking, same note |
| Superseded golden datadir, after the new golden passes its manifest check | Remove without asking, same note |
| Temporary containers and volumes the agent itself created in this task | Remove without asking, same note |
| Lanes in BROKEN with unsaved logs the user may need | Ask first |
| Any resource with no dispatcher label, or whose label is unknown | Always ask, one item at a time |
| Bulk prune or sweep commands with wide filters | Always ask; show the list first |
| BASE_ENV, its database server, CI slots, proxies, shared images | Never touch |
| Anything outside the owned label set | Always ask, with explicit per-item confirmation |

General rules: look before changing, show the exact command before destructive steps, and prefer reversible moves (quarantine name before deletion).
