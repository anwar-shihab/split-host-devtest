# Rollout, decision register, and operating rules

Placeholders as defined in SKILL.md: DEV_SERVER, TEST_DEVICE, BASE_ENV, LANE, <app>, <site>.

## 1. Phased rollout

Each phase: goal, steps, verification, rollback. Finish and verify a phase before the next.

### Phase 0: Inventory
- **Goal:** know what exists before changing anything.
- **Steps:** list services, containers, volumes, scheduled jobs, listening ports, disk, swap, CPU/RAM on both hosts, repos, worktrees, lockfiles, and existing test benches. Hardware figures go in the private decisions doc, not the skill.
- **Verify:** every item has an owner or is tagged "unknown, ask".
- **Rollback:** read-only; treat everything on disk as in use until proven otherwise.

### Phase 1: Private network and restricted SSH
- **Goal:** DEV_SERVER reaches TEST_DEVICE over a private mesh VPN only.
- **Steps:** join both hosts to the mesh. Confirm a direct path, not a relay. Create one dedicated SSH key bound to a forced command (the dispatcher entry script). Disable port forwarding, agent forwarding, and PTY for that key. Make no firewall or security-group changes.
- **Verify:** the direct path is confirmed. A non-whitelisted command is refused and logged. No new listening ports appear.
- **Rollback:** remove the key line. Leave the VPN join unless it caused the problem.

### Phase 2: Container image on both hosts
- **Goal:** the same rootless image builds on both hosts and runs a synthetic fixture.
- **Steps:** pinned base image, rootless Podman or Docker (no root daemon). One container per bench holding DB, cache, and app. Browser runner as a sidecar in the same pod. Seed a tiny synthetic fixture, never real data.
- **Verify:** image digests match on both hosts; fixture bench passes a health check; browser sidecar loads a page with no external network; cap-drop ALL, no-new-privileges and memory/CPU caps active; browser has larger shm size (or `--disable-dev-shm-usage`) and `--no-sandbox`.
- **Rollback:** remove the fixture containers and image.

### Phase 3: Dispatcher, decision log, preflight
- **Goal:** all routing goes through one validating, logging entry point.
- **Steps:** a fixed verb list (probe, start, heartbeat, cancel, status, logs, artifacts, put-base, put-pack, metrics, lane-up, sync, test, reset, renew, lane-down). Strict per-token regex, length caps, no `eval`. Uploads via stdin with byte caps and path confinement; reject absolute paths, `..`, device files, and escaping symlinks. Log every routing decision and data egress (bytes, sha256, destination). Preflight (health, disk, RAM, power) before any start.
- **Verify:** malformed tokens are refused and logged. A failed preflight blocks the start.
- **Rollback:** disable the forced-command key. The agent reverts to reporting only.

### Phase 4: Safety
- **Goal:** real-data copies cannot reach the outside world, even by accident.
- **Steps:** hardening routine (mute mail, pause scheduler, disable mail accounts, blank integration credentials, set host name to the lane URL). Add an egress gate and a failover wait. Check disk encryption.
- **Verify:** an outbound probe from a hardened lane fails. The scheduler reports paused.
- **Failover rule:** automatic failover waits for the remote watchdog deadline, so a rerun never overlaps a live job. Test the wait.
- **Rollback:** revert the egress gate. Hardening is one-way; rebuild the copy instead.

### Phase 5: Cheap speed wins
- **Goal:** remove waste before adding parallelism.
- **Steps:** direct VPN path. Swap on DEV_SERVER (OOM protection). flock build semaphore and capped Node heap. One node_modules per lockfile hash, shared by worktrees; per-session bundler caches. Worktrees, not full-copy clones. Per-phase timestamps in every run.
- **Verify:** per-phase timings before and after.
- **Rollback:** each change is one config toggle.

### Phase 6: Measured pilot lane
- **Goal:** measure one lane before scaling.
- **Steps:** create one lane via the dispatcher; record time-to-ready, peak RAM and reset time; compare with the disposable-bench baseline.
- **Verify:** lane count is derived from measured peak RAM, not guessed.
- **Rollback:** tear down the pilot lane through the dispatcher.

### Phase 7: Lanes, golden copy, and refresh
- **Goal:** restore the base DB once; reset lanes by copying.
- **Steps:** restore the golden copy once, migrate, harden, shut down cleanly; keep only the latest (not a backup). Each lane gets its own copy (two DB servers cannot share a datadir). At each lane-up, fingerprint-check BASE_ENV; if it changed, stream the dump once, rebuild golden with bulk-load-tuned settings, harden, shut down, and replace the old copy. Running lanes keep their data until reset. Reports record the golden fingerprint.
- **Order after restore:** restore, harden, set admin password, clean shutdown or snapshot.
- **Verify:** a changed fingerprint triggers a rebuild. Reports carry the fingerprint.
- **Rollback:** keep the old golden copy until the new one is verified. Fall back to a full restore per job (slow but correct).

### Phase 8: Tests as code and frontend parity
- **Goal:** tests are reproducible and exercise what production ships.
- **Steps:** e2e specs committed in the repo; fixtures seed or skip; secrets from the environment only; one acceptance file per task. One lockfile, a pinned runtime, frozen installs, CI builds the frontend, one shared builder recipe. Test builds use an explicit test env file and record the bundle hash.
- **Verify:** the CI frontend build passes. Two builders produce the same hash for the same commit.
- **Rollback:** revert the lockfile consolidation in its own commit.

### Phase 9: DEV_SERVER hygiene
- **Goal:** keep the dev host stable under concurrent AI sessions.
- **Steps:** cap concurrently benched AI sessions. Set swap and OOM headroom. Remove stale DEV_SERVER worktrees with git; remove TEST_DEVICE volumes through the dispatcher only.
- **Verify:** a concurrent load run has no OOM kills.

### Phase 10: Docs consistency
- **Goal:** docs describe only what is built.
- **Steps:** one architecture doc and one runbook. Tag each claim "built" or "planned". Check that every documented command exists.
- **Verify:** no documented claim is untrue.

## 2. Decision register

Add to the table below: **Admin channel to TEST_DEVICE** (default: none; chosen when the device is unattended: key-only admin account used only by the DEV_SERVER agent for deploys and maintenance, tests still via the job channel) and **Automatic disk unlock** (default: off; needed if the unattended device must survive reboots).


Ask the user for each row before the dependent phase; record the answer in the decisions doc.

| Decision | Default recommendation | Chosen in this setup |
|---|---|---|
| Real data to TEST_DEVICE | Only with verified disk encryption; otherwise synthetic data | Yes, after disk encryption is verified |
| Data at rest / golden copy | One latest golden copy on device, refreshed on base change | Same |
| Anonymisation | Required if the device is shared or less trusted | Open: record the user's answer |
| LLM reads real data | Ask: this sends data to the model provider | Accepted when it speeds up the work |
| Who drives tests | Agent, always on TEST_DEVICE, via the dispatcher | Same; DEV_SERVER runs no feature benches |
| Lane cap | Floor of (device RAM minus headroom) / peak RAM per lane | Set from the pilot measurement |
| TTLs | Short job TTL; lane idle TTL at most 24 h, explicit renew | Lanes exempt from short job TTLs; idle TTL 24 h max |
| Teardown policy | Agent removes its own dispatcher-created items, noting each; asks for the rest | Same; BASE_ENV, CI slots, DB servers, proxies never touched |
| Frontend canonical builder | One lockfile, one recipe, CI builds the frontend | One lockfile, pinned runtime, CI builds the frontend |
| Fallback policy | Never silent; report; local run only with explicit flag | Same |

## 3. Operating rules

- Show every script before running it, and say what it changes.
- Small reversible steps: one change, one verification.
- Per-item confirmation for anything not created via the dispatcher.
- Never silently substitute DEV_SERVER for TEST_DEVICE; report the outage.
- Record decisions in the decisions doc, date-free ("chosen: ...").
- Verify claims; measure before optimising; keep docs consistent with code.

## 4. Anti-patterns and lessons learned

- **Local bench instead of the test device.** Rejected by the user; report the outage.
- **Restoring a large dump per disposable job.** About half the run time. Use a golden copy.
- **Admin password set before a restore.** The restore overwrites it. Set it after.
- **Conditional failover wait.** Effectively disabled; a rerun overlapped a live job. Make the wait unconditional to the deadline, and test it.
- **Fixed sleeps.** One audit lost 180 s to two fixed 90 s waits. Wait for selectors.
- **Full-copy clone benches,** each duplicating the app and virtualenv. Use worktrees with shared dependencies.
- **CI never built the frontend.** Two builders disagreed on runtime and package manager, with three lockfiles. Consolidate.
- **Rsync, or a shell in the allowlist.** A second parser or false control. The container is the boundary.
- **Headless browsers killed by OOM.** Add swap and a concurrency cap.
- **Stale docs claiming unbuilt features.** Tag claims built or planned.
