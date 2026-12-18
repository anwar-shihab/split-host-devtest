---
name: split-host-devtest
description: Architecture and operating rules for developing on an always-on DEV_SERVER (cloud VM) while running all bench, integration, migration and UI tests on a separate TEST_DEVICE (physical laptop/desktop) over a private mesh VPN. Use when setting up, extending, debugging or operating such a two-machine dev/test split - parallel feature lanes, golden database copies, restricted SSH dispatch, rootless containers, real-data safety, test evidence, several projects on one test device, and the ledger of every bench created and torn down - or when asked where a test or bench should run.
---

# split-host-devtest

Two machines, two jobs:

- **DEV_SERVER** - always-on cloud VM. Code editing, git worktrees, parallel AI coding sessions, frontend builds, static checks and DB-free unit tests, the base environment (BASE_ENV, source of truth data), CI slots, and orchestration (dispatcher, registry, decision log).
- **TEST_DEVICE** - physical machine on a private mesh VPN. Every bench / integration / migration / UI test and every verification runs here, in rootless containers. Plenty of disk, limited RAM, kept awake only on AC power.

The agent always runs the tests, and always on TEST_DEVICE, driven from the DEV_SERVER session that wrote the code through a restricted SSH forced command. Results, screenshots and traces come back to that session.

## Core rules (apply every time)

1. **Tests run on TEST_DEVICE.** Never quietly create a bench on DEV_SERVER to "get it done". If TEST_DEVICE cannot take the job, say so and fix the blocker. Local runs only with an explicit `--local`; any automatic failover waits until the remote watchdog deadline has passed so it never overlaps a live remote job.
2. **Lanes, not throwaway benches.** One long-lived bench (LANE) per feature/fix branch, started from a per-lane copy of the **golden** database (restored once, migrated, hardened, cleanly shut down). Reset = copy golden back, in seconds. Sync = upload changed files, auto-reload; migrate only when schema/patch files changed.
3. **Golden follows BASE_ENV.** At every lane-up, fingerprint BASE_ENV; if it changed, rebuild golden (one copy only, not a backup). Every test report records the golden fingerprint it ran on.
4. **Real data is hardened and contained.** Order after any restore: restore -> migrate -> harden (mute email, pause scheduler, disable email accounts and third-party integration credentials, set host name) -> set admin password -> clean shutdown/snapshot. Containers holding real data have no network by default; any grant comes only after hardening. The container is the security boundary, not the command allowlist.
5. **One restricted job channel, one admin channel.** Mesh VPN, no public ports, one SSH key with a forced command exposing a fixed verb list. No shell, no rsync, no port forwarding. Log every routing decision and every data egress (bytes, sha256, destination). If the device is unattended and the user authorizes it, a separate key-only admin account lets the DEV_SERVER agent deploy and maintain it; tests still use the job channel.
6. **Tests are code.** Specs, fixtures (seed or SKIP), acceptance files and evidence (commit, lane, image, golden fingerprint, JUnit, screenshots, traces) live in repos and artifact folders. No fixed sleeps.
7. **What ships is what is tested.** One lockfile, pinned runtime, frozen installs, CI builds the frontend, every builder uses the same recipe, test env file only.
8. **Teardown.** The agent removes what it created through the dispatcher (lanes, lane data, superseded golden) without asking and leaves a one-line note. Exception: a BROKEN lane whose logs may still be needed (ask first). It never touches BASE_ENV, CI slots, DB servers, proxies or shared images. Anything else not created through the dispatcher needs explicit per-item confirmation.
9. **Projects are namespaces.** Every job and lane belongs to a project with its own profile (image, framework version, data class `real` or `fictional`, golden source, caps). On TEST_DEVICE everything lives under `projects/<project>/{golden,lanes,jobs}`; containers are named and labelled per project. A `fictional` project never receives real data.
10. **Every bench is in the ledger.** The dispatcher refuses work without `--project` and `--why`, and appends `requested / routed / created / synced / tested / reset / renewed / failed / torn_down` events to an append-only ledger on DEV_SERVER (with a device-side copy). Every `created` ends in one `torn_down`. Reports quote ledger ids.
11. **Look before changing.** Show scripts before running them, keep steps small and reversible, measure before optimising, verify claims before relying on them, keep docs consistent with reality.

## Where to read next

| Need | Read |
|---|---|
| Roles, routing, preflight, control channel, isolation, failover, "why not X" | [references/architecture.md](references/architecture.md) |
| Lane lifecycle, golden copy build/refresh/reset, capacity, teardown table | [references/lanes-and-golden-data.md](references/lanes-and-golden-data.md) |
| What runs where, tests-as-code layout, evidence contract, Playwright rules, frontend parity, feature-branch workflow | [references/testing.md](references/testing.md) |
| Threat model, forced-command design, egress gating, data at rest, hardening, LLM data flow, anonymisation | [references/security-and-data.md](references/security-and-data.md) |
| Measuring, time sinks, RAM/disk budgets, dev server safety, laptop specifics, pilot gate | [references/sizing-and-performance.md](references/sizing-and-performance.md) |
| Phased setup from scratch, decision register, daily operating rules, lessons learned | [references/rollout-and-decisions.md](references/rollout-and-decisions.md) |
| Several projects on one device: profiles, folder layout, naming, the bench ledger and its queries | [references/projects-and-ledger.md](references/projects-and-ledger.md) |

## Quick workflow: test a feature branch

1. On DEV_SERVER: work in a git worktree; run static checks and DB-free unit tests there.
2. `lane-up --project <p> --why "<purpose>" <branch>` -> dispatcher preflights TEST_DEVICE, checks the golden fingerprint against BASE_ENV (rebuilds golden if stale), creates the lane from a golden copy.
3. Build the frontend on DEV_SERVER with the pinned recipe and test env; `sync` code and built assets to the lane.
4. `test <acceptance-file>` -> specs run on TEST_DEVICE inside the lane's pod; evidence returns to DEV_SERVER.
5. Iterate with `sync` + `test`; `reset` when data needs to be clean again.
6. When the branch is done or merged: `lane-down` (or let the idle TTL expire).

## Before first use on a new server/device pair

Go through the decision register in `references/rollout-and-decisions.md` with the user: real data to the device, golden copy at rest, anonymisation, AI reading real-data screenshots/logs, lane cap and TTLs, teardown policy, canonical frontend builder, fallback policy. Record each answer.
