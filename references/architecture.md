# Architecture: DEV_SERVER + TEST_DEVICE

## Goal

Run many parallel feature and fix threads, each driven by an AI coding session, without letting heavy stateful tests starve the machine that edits code, and without letting the test machine's limited RAM and power budget become the bottleneck.

## Roles

| Role | Runs on | Does | Never does |
|---|---|---|---|
| DEV_SERVER | Always-on VM | Editing, git worktrees, parallel AI sessions, frontend builds, lint, typecheck, unit tests that need no DB, BASE_ENV, CI slots, dispatcher, lane registry, decision log | Feature test benches |
| TEST_DEVICE | Physical laptop or desktop on a private mesh VPN | Lanes (long-lived benches), bench/UI/integration/migration tests, golden DB copy, browser runners | Source editing, orchestration |
| BASE_ENV | DEV_SERVER | Source-of-truth data and config that everything is copied from | Test writes |
| Dispatcher | DEV_SERVER (client) and TEST_DEVICE (forced-command entry) | Routing, preflight, lane lifecycle, logging | Anything outside its verb list |

## Why the split

- Test benches are bursty and RAM-heavy. The machine that hosts editors and parallel AI sessions must stay responsive.
- A physical device can sleep or drop off the network. The always-on server is the single source of truth for code, data and history.
- Measured bottleneck: disposable per-job benches spent about half of each run restoring a large SQL dump. A golden copy plus per-lane fast copies removed that cost.

## Routing rules

Goes to TEST_DEVICE:
- Any test that needs a database, a running app server, a browser, migrations, or seeded fixtures.
- Acceptance runs and any run whose result is stored as evidence.
- Frontend end-to-end tests.

Stays on DEV_SERVER:
- Lint, format, typecheck, unit tests with no DB.
- Frontend production build (then shipped to TEST_DEVICE as an artifact).
- Dependency install, doc and config checks.

Rules:
- When in doubt, route to TEST_DEVICE.
- Never run a feature bench locally on DEV_SERVER to get unblocked. Local execution is only allowed by an explicit user flag (for example `--local`).

## Preflight checks before dispatch

Run inside `probe`, before any `start` or `lane-up`. Any failed check refuses the request and names the check. No partial starts.

1. Reachable: mesh path up, forced-command key answers. Record whether the path is direct or relayed.
2. On AC power. Battery means refuse, not warn.
3. Sleep and suspend inhibited: a named inhibitor is held.
4. Free disk above a floor: `floor = golden_size + lanes * per_lane_disk + headroom`.
5. Free RAM above budget: `available >= lanes * per_lane_ram + os_reserve`.
6. Lane cap not exceeded.
7. Golden fingerprint matches BASE_ENV, or a refresh is scheduled and the run waits for it.

Sizing formula: see lanes-and-golden-data.md section 7 (it keeps 20 percent headroom and counts browsers per concurrent test, not per lane). Hypothetical worked example, same numbers as there: a 16 GB device, a 3 GB reserve, 2.5 GB per idle lane, 1 GB per browser, 2 concurrent browsers gives 3 lanes. Pilot one lane, measure, then raise the cap.

## Control channel

- Private mesh VPN only. No public ports, no firewall or security-group changes.
- One SSH key bound to a forced command (a dispatcher entry script). No interactive shell is granted.
- Fixed verb list: `probe`, `start`, `heartbeat`, `cancel`, `status`, `logs`, `artifacts`, `put-base`, `put-pack`, `metrics`, `lane-up`, `sync`, `test`, `reset`, `lane-down`, `renew`. Unknown verbs are rejected and logged.
- Input validation:
  - Every argument must match a strict per-field regex. Length caps apply.
  - No eval, no shell interpolation of arguments.
  - Uploads are read from stdin with a byte cap and a sha256 check. Paths are confined to the lane directory.
  - Archive extraction rejects absolute paths, `..` components, device files, and symlinks that escape the root.
- No rsync or rrsync. A second parser widens the surface. Code sync reuses the pack upload path.
- Honesty about the boundary: an allowlist that includes `bash` or `sh` is cosmetic. The real boundary is the container and the forced command.

### Admin channel (unattended test device)

TEST_DEVICE is often parked somewhere nobody can reach physically. Then the DEV_SERVER agent must be able to maintain it without a person at the keyboard. Use two separate channels:

| Channel | Account | Used for | Not used for |
|---|---|---|---|
| Job channel | unprivileged dispatcher user, forced command | every test job and lane (so everything is validated and logged) | deploys, admin |
| Admin channel | separate key-only admin account, passwordless sudo, reachable only over the mesh VPN from DEV_SERVER | deploying dispatcher code, loading or patching images, config, health checks, maintenance | running tests (tests always go through the job channel) |

Rules for the admin channel:

- It exists only with the user's explicit authorization, recorded in the decision register. Never give the user steps to run at the device once it exists.
- Before any change on the device, back up what you replace (in the admin user's home) and verify checksums after. Deploy the device side of a protocol change before, or together with, the dispatcher side.
- Never reboot an unattended device unless it can come back by itself. A disk encrypted with a passphrase-only key stops at the unlock prompt. Either enroll a TPM/automatic unlock (a user decision: it weakens protection if the device is stolen) or treat a reboot as needing a person.
- Check that the VPN daemon and SSH server start at boot, that no automatic update reboots are scheduled, and that sleep is inhibited on AC power.
- Log every admin action (what, when, backup path) in the decision log.

## Isolation model

- Rootless Podman: no root daemon, runs without sudo, Docker-compatible CLI. Same image digest on both hosts.
- One container per bench, holding DB, cache and app together. Avoid multi-container compose stacks per bench: each one multiplies RAM on a limited device.
- Browser runner as a sidecar in the same pod. It shares the pod network namespace, which still has no external route. Set shared memory size (1 GB) on the pod itself (containers share the pod's IPC namespace) or disable dev-shm usage in the browser. Browsers under dropped capabilities need no-sandbox flags. Count its RAM per lane.
- Network none for any bench holding real data. External egress is granted only after hardening (below). No published ports: the dispatcher reaches a lane only through its verbs, which exec into the pod.
- Container hardening: all capabilities dropped, no-new-privileges, unprivileged user inside a user namespace, memory and CPU caps, read-only root where practical.
- Lanes carry a distinct label and ID pattern, are excluded from orphan-volume sweeps and short job TTLs, have an idle TTL of 24 hours or less, and need an explicit `renew` to extend.

## Golden data and lanes

- TEST_DEVICE keeps one golden copy of the base DB: restored once, migrated, hardened, cleanly shut down. Only the latest copy is kept. It is not a backup.
- Each lane gets its own fast copy (a copy of the cleanly shut down datadir, or a verified overlay mount). Two DB servers cannot share one datadir.
- Reset means copying golden back over the lane. Seconds, not minutes.
- Refresh: at each `lane-up`, compare the fingerprint to BASE_ENV. If it changed, stream the dump once, rebuild golden with bulk-load-tuned DB settings, harden, shut down cleanly, and swap the old copy out. Running lanes keep their data until their next reset.
- Order after restore: restore, then harden, then set the admin password, then clean shutdown and snapshot. Setting the password before the restore lets the restore overwrite it.
- Hardening (mandatory before any network is granted): mute outgoing email, pause the scheduler, disable mail accounts, blank third-party integration credentials (payments, invoicing, telephony, chat, notifications, AI connectors), and set the host name to the lane URL.
- Code sync: upload changed files via the pack path. Run migrations only when schema or patch files changed. Build the frontend on DEV_SERVER and ship the output.

## Data policy (record the decision, ask the user)

- Whether real data may rest on TEST_DEVICE (disk encryption verified first; cleanup sweep for snapshots, logs, artifacts).
- Whether anonymisation is required.
- Whether the AI agent may read screenshots and logs containing real data. That sends them to the model provider, so it needs an explicit decision.

## Failover rules

- Never silent. If TEST_DEVICE is unreachable, report it. Local execution on DEV_SERVER needs an explicit user flag.
- Automatic failover may start only after the remote watchdog deadline has passed, so a rerun never overlaps a still-running remote job. The wait must be unconditional: making it depend on the task kind or a config list can silently disable the guard.
- Every remote job has a deadline. The watchdog kills the job's container at the deadline. A missing heartbeat counts as dead only after the deadline.
- `cancel` is idempotent.

## Logging and decision log

- Every routing decision (task, host, reason, preflight results) and every data egress (destination, bytes, sha256).
- Every test run: commit, lane, image version, golden fingerprint, JUnit results, screenshots, traces.
- Every teardown.
- Decision log: an append-only file on DEV_SERVER recording each decision and its reason.

## Teardown

The agent tears down what it created through the dispatcher (lanes, lane data, logs, artifacts, superseded golden copies) without asking, with a one-line note. Exception: a BROKEN lane whose logs may still be needed is asked about first. It never touches BASE_ENV, CI slots, the DB server, proxies or shared images. Anything else not created through the dispatcher needs per-item confirmation.

## Diagram

```
  +------------------------- DEV_SERVER (always on) ---------------------+
  |  AI sessions, worktrees --> dispatcher client                         |
  |  lint, typecheck, unit tests, frontend build      BASE_ENV (source)   |
  |  lane registry, decision log                                          |
  +----------------------------------|------------------------------------+
                                     |  private mesh VPN
                                     |  one SSH key, forced command,
                                     |  fixed verbs, validated input
  +----------------------------------v------------------------------------+
  |  TEST_DEVICE (AC power only)                                          |
  |  dispatcher entry --> preflight --> lanes                             |
  |     lane A:  [ DB + cache + app ]  +  [ browser sidecar ]  net: none  |
  |     lane B:  [ DB + cache + app ]  +  [ browser sidecar ]             |
  |  golden DB copy (latest only) --copy/overlay--> lanes                 |
  +-----------------------------------------------------------------------+
```

## Why not X

- **Docker daemon.** A root-privileged, always-on service with a larger attack surface that competes for RAM. Rootless Podman runs the same images without it.
- **Compose-style multi-container per bench.** Each bench costs several times the RAM on a limited device. One container per bench plus a browser sidecar fits.
- **NFS or shared mounts.** Shared writable state between lanes causes cross-lane contamination and locking problems. DB datadirs cannot be shared between servers.
- **rsync or rrsync.** rrsync still parses paths and flags, a second parser. The pack upload path is the one validated entry point.
- **A shell for the test-device agent.** Any allowlist containing a shell is cosmetic. Forced-command verbs with validated input keep the device's actions to a known set.
