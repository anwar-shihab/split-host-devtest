# Sizing and performance: DEV_SERVER and TEST_DEVICE

Measure first, size second. Every number here is a placeholder to replace with your own measurements. Example figures are hypothetical.

## 1. Measurement-first method

1. Add per-phase timestamps to every lane verb. Useful phases: lane-up, artifact transfer, DB restore, hardening, app boot and readiness, migration, asset sync, reload, test body, reset, teardown. Log start, end, duration and bytes moved, and store them with the run report.
2. Sample resources during a run, not only at the end: container stats (for example `podman stats --no-stream` on an interval, written to a log), host free memory, and disk I/O.
3. Read pressure stall information from `/proc/pressure/memory`, `cpu` and `io`. Sustained memory stalls mean the host is short of RAM even before heavy swapping shows up.
4. After each run, check for OOM kills: kernel log entries and container exit codes (137 usually means killed). A silently killed browser or worker looks like a flaky test.
5. Check the network path before blaming it. Use the mesh VPN's status or netcheck command to confirm a direct path rather than a relay. Then compute implied throughput = bytes transferred / elapsed seconds from the logged transfers. If it is far below the link speed, investigate the path or the transfer, not the code.
6. Optimise only the phase that dominates the measured total.

## 2. Typical time sinks and fixes

- **SQL dump restore.** Usually the largest cost in a disposable bench. Fix: restore once into a golden copy, migrate and harden it, shut it down cleanly, and start each lane from a copy of that data directory (plain copy of a cleanly stopped datadir, or a verified overlay mount). For the golden rebuild, relax flush, durability and binary-log settings only during the bulk load, then restore normal settings before the clean shutdown.
- **Throwaway site creation.** If a later restore overwrites what creation wrote, the work is wasted. Restore first, then create or configure.
- **Fixed sleeps in UI tests.** Replace them with waits on a selector, a network response or an API condition. Sum the sleeps in one suite; the total is usually a surprise.
- **Container start.** Keep the image present on both hosts, avoid per-job pulls, keep lanes long-lived, and run DB, cache and app in one container.
- **Transfer dedupe.** Hash files and upload only changed content through one upload path. Never re-send an unchanged artifact or base dump.
- **Parallel test sharding.** Do it only after one lane is measured, because it multiplies RAM.

For Frappe, Django or Rails-style apps: the restore is a database import followed by migrations; site creation is the framework's new-site command. Dev servers that reload code on change make a process supervisor unnecessary unless measurements show a need.

## 3. RAM budget formulas

Lane (one test bench):

`lane_ram = (db_buffer_pool + app_workers x worker_rss + background_worker_rss + cache_rss) x 1.2`

- `db_buffer_pool`: keep small for test-sized data.
- `worker_rss`: measure one worker under the real test load.
- `1.2`: overhead margin.
- Browsers are not part of `lane_ram`. Budget `browser_rss` of 0.5 to 1 GB per concurrent headless browser, counted per running test (lanes-and-golden-data.md section 7).

Dev server:

`dev_ram = reserved_os + sum(per_ai_session) + sum(active_builds x node_heap_cap) + db_server + ci_slots x ci_slot_ram`

Keep at least 20% of total RAM as headroom.

**Hypothetical worked example (not a real machine; same numbers as lanes-and-golden-data.md section 7):** a 16 GB test device, a 3 GB reserve, 2.5 GB per idle lane, 1 GB per browser, 2 concurrent browsers. usable = 0.8 x 16 - 3 = 9.8 GB; minus 2 GB for browsers = 7.8 GB; 7.8 / 2.5 gives 3 lanes.

**Hypothetical example:** a 32 GB dev server reserves 6 GB for OS and DB. Four AI sessions at 1.5 GB = 6 GB. Two concurrent builds at a 3 GB heap cap = 6 GB. Two CI slots at 2 GB = 4 GB. Total 22 GB, leaving 10 GB (31%) headroom.

## 4. Disk budgeting

- A full-copy clone bench duplicates the whole app tree and its dependencies (often several GB) per bench. Use git worktrees that share one dependency install instead.
- Container image layers are shared by all containers from one image. Only the writable layer and volumes are per lane. Do not bake per-lane data into the image.
- Keep one `node_modules` per lockfile hash. Worktrees with the same lockfile share it; a new hash creates one new install.
- Give each session its own bundler or compiler cache directory to avoid lock contention between parallel builds.
- Keep one golden copy (latest only). Size lane copies from the DB size, and reclaim them at lane teardown.
- Reserve space for logs, artifacts, traces and screenshots, and run a retention sweep with age and size caps.

## 5. Dev server safety

- A swap file is an OOM safety net, not capacity. Use low swappiness so swap is used only under real pressure.
- Wrap every frontend build in `flock` on one lock file, and cap each build's Node heap (`--max-old-space-size`).
- Cap concurrently benched AI sessions in the dispatcher, from the RAM budget. Queue the rest.
- Run no feature test benches on the dev server.

## 6. Laptop specifics (TEST_DEVICE)

- Keep it awake only on AC power. On battery, allow sleep so it does not drain or overheat.
- Lid: set close-lid to "do nothing" only on AC and only while it serves as a test host. Verify with a test close.
- Suspend inhibitor: hold one (for example via systemd-inhibit) while a run is active, and release it when the run ends.
- Thermals: sustained builds throttle thin chassis. Use airflow, watch temperature and throttle counters under load, and cap parallel lanes if throttling appears.
- Battery: use a charge limit if the hardware offers one, and keep long runs on AC.

## 7. Pilot gate checklist

Do not add lanes until this passes for one lane:

- [ ] One lane brought up from cold, with every phase timed.
- [ ] Lane RAM measured at idle and under the full test; budget formula updated with real numbers.
- [ ] Reset (golden copy to lane) measured.
- [ ] No OOM kills and no sustained memory stalls over three consecutive runs.
- [ ] Golden fingerprint recorded in every report.
- [ ] Device-down path tested: report, no silent fallback.
- [ ] Pilot teardown leaves no orphaned volumes.

Then add lanes one at a time, re-measuring after each.

## 8. Target metrics

Starting points only; replace them with your baseline after the pilot.

| Metric | Target | Measured by |
|---|---|---|
| Cold lane start (to ready) | under 2 min | lane-up phase timestamps |
| Lane reset (golden to lane) | under 30 s | reset phase timestamp |
| Sync and reload (small change) | under 20 s | sync phase timestamp and bytes |
| Test run (targeted spec) | from baseline, no fixed sleeps | test phase timestamp |
| Memory stalls during a run | no sustained full stall | PSI sampling |
| OOM kills per 10 runs | 0 | kernel log and exit codes |
