# split-host-devtest

A Claude Code skill (also readable as a plain design guide) for a **two-machine development setup**:

- **DEV_SERVER**: an always-on cloud VM where code is written, often by several AI coding sessions working in parallel on separate git worktrees.
- **TEST_DEVICE**: a physical laptop or desktop on a private mesh VPN. Every bench, integration, migration and UI test runs here, inside rootless containers.

It is aimed at stateful web apps (a SQL database, a background worker, a compiled frontend), for example Frappe/ERPNext, Django or Rails. The patterns are stack-agnostic.

## Why

Disposable test benches are slow and eat disk. Most of their time goes into restoring a database dump and creating throwaway sites, not into the tests. Meanwhile the cloud dev box runs out of RAM and disk once several feature branches each want their own bench. This skill describes an architecture that:

- moves all test execution to a cheap physical device with plenty of disk;
- keeps one **golden** copy of the base database on that device, refreshed whenever the base data changes, so a bench resets in seconds instead of minutes;
- runs one long-lived **lane** (bench) per feature branch, so many features can be tested in parallel;
- drives everything from the dev session through **one restricted SSH forced command** (a fixed verb list, no shell, no public ports);
- treats copies of real business data carefully: egress gating, hardening after restore, no network inside data containers, encryption at rest, and explicitly recorded decisions;
- keeps tests as code, with an evidence trail (commit, lane, image, golden fingerprint, JUnit, screenshots);
- separates projects on the test device (own image, golden copy, data rules and folders per project) and records every bench in an append-only ledger: why it was created, what was tested on it, and when it was torn down.

## Contents

| File | What it covers |
|---|---|
| `SKILL.md` | Core rules, quick workflow, and an index. Loaded by Claude Code when the skill triggers. |
| `references/architecture.md` | Roles, routing, preflight, control channel, isolation, failover, "why not X". |
| `references/lanes-and-golden-data.md` | Lane lifecycle, golden copy build, refresh and reset, capacity planning, teardown policy. |
| `references/testing.md` | What runs where, tests-as-code layout, evidence contract, Playwright rules, frontend build parity. |
| `references/security-and-data.md` | Threat model, forced-command design, egress, data at rest, hardening, LLM data flow, anonymisation. |
| `references/sizing-and-performance.md` | Measuring, time sinks, RAM and disk budgets, dev-server safety, laptop specifics, pilot gate. |
| `references/rollout-and-decisions.md` | Phased setup from scratch, decision register, operating rules, lessons learned. |
| `references/projects-and-ledger.md` | Several projects on one device: project profiles, folder layout, naming, and an append-only ledger of every bench (why it was created, what was tested, when it was torn down). |

## Install

Personal (all your projects):

```bash
git clone https://github.com/Anwar-Shihab/split-host-devtest.git ~/.claude/skills/split-host-devtest
```

Per project (shared with the team through the repo):

```bash
git clone https://github.com/Anwar-Shihab/split-host-devtest.git .claude/skills/split-host-devtest
```

Claude Code picks it up automatically. It triggers when you ask where a test should run, how to set up or operate the dev/test split, or how to handle benches, lanes, golden data or test evidence.

## Binding it to your own machines

The skill uses placeholders:

| Placeholder | Fill in |
|---|---|
| `DEV_SERVER` | Your always-on dev machine: host name, user, where worktrees live |
| `TEST_DEVICE` | Your test machine: VPN host name, SSH user, forced-command path |
| `BASE_ENV` | The environment whose database is the source of truth for the golden copy |
| `LANE` | Your naming scheme for per-branch benches |
| Dispatcher | Path and usage of your dispatcher script, config file, decision log, artifact folder |

 Keep the concrete details of your setup in a separate **private** skill or `CLAUDE.md` that says "this environment implements split-host-devtest" and maps each placeholder to your host names, dispatcher path, commands and current status. Keep that file out of any public repo.

## Status

This is a design and operating guide distilled from a working setup, not a packaged tool. Scripts are intentionally not included, because they are environment-specific. Measure on your own hardware before you rely on the example numbers, which are hypothetical.

## License

MIT. See `LICENSE`.
