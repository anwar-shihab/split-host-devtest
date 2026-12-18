# Testing in the DEV_SERVER + TEST_DEVICE architecture

This file describes how tests are split, driven and evidenced when a development server (DEV_SERVER) and a physical test device (TEST_DEVICE) work together. Placeholders: DEV_SERVER, TEST_DEVICE, BASE_ENV (the base or golden source environment), LANE (a long-lived test bench per branch), `<app>`, `<site>`.

## 1. Where each check runs

| Check | Examples | Runs on | Reason |
|---|---|---|---|
| Static | formatting, import order, secret scan, schema lint | DEV_SERVER | no state, seconds |
| Lint | backend and frontend linters | DEV_SERVER | source only |
| Typecheck | mypy, tsc, similar | DEV_SERVER | source only |
| Unit, no DB | pure functions, serializers with fakes | DEV_SERVER | no database or network |
| Unit, DB-backed | model tests that need a database | TEST_DEVICE | needs a lane |
| Bench / integration | API calls against a running app, DB and worker | TEST_DEVICE | needs a lane |
| Migration | apply patches to golden and lane copies, check re-run is a no-op | TEST_DEVICE | needs real schema |
| UI (e2e) | browser specs | TEST_DEVICE | needs running stack and browser sidecar |
| Verification | acceptance file per task, evidence capture | TEST_DEVICE | the authoritative run |
| Frontend build | production bundle | DEV_SERVER, shipped to TEST_DEVICE | build once, ship the artifact |

Rules:
- The agent runs bench, UI, integration and migration tests only on TEST_DEVICE.
- There is no silent fallback to DEV_SERVER. If TEST_DEVICE is unreachable, the agent reports that. A local run happens only when the user explicitly asks for it (for example a `--local` flag), and the report says so.
- Any automatic failover waits until the remote job's watchdog deadline has passed, so a rerun never overlaps a job that is still running.

## 2. How the agent drives tests

The agent runs in a dev session on DEV_SERVER. It never gets a general shell on TEST_DEVICE. It calls a dispatcher over a private mesh VPN with one SSH key bound to a forced command. The dispatcher exposes a fixed verb list:

- Device: `probe`, `metrics`, `put-base`, `put-pack`
- Lane: `lane-up`, `sync`, `test`, `reset`, `renew`, `lane-down`
- Job: `start`, `heartbeat`, `status`, `logs`, `artifacts`, `cancel`

Controls:
- Strict per-token regex parsing, length caps, no eval.
- Uploads are read from stdin with byte caps and path confinement.
- Archive extraction rejects absolute paths, `..` segments, device files and symlinks that escape the root.
- Code sync reuses the pack upload path. Do not add a second sync parser (no rsync-style forwarder).
- Every routing decision and every data egress is logged with bytes, sha256 and destination.

Honesty note: an allowlist that contains a shell is cosmetic. The real boundary is the container: no network, all capabilities dropped, no-new-privileges, rootless user namespaces, memory and CPU caps.

Long jobs run detached. The agent calls `start`, then polls `status` and `heartbeat` instead of holding one SSH call open.

## 3. Tests as code

Repository layout (per repo, `<app>` is the app directory):

```
<app>/backend/tests/unit/           DB-free, runs on DEV_SERVER
<app>/backend/tests/integration/    runs on TEST_DEVICE
<app>/frontend/tests/e2e/           Playwright specs
<app>/frontend/tests/e2e/fixtures/  seed-or-skip helpers
acceptance/<task-id>.yaml           one per task
```

Rules:
- Fixtures seed the records they need. If seeding is impossible, the spec SKIPs with a reason. A skip is never reported as a pass.
- Secrets come only from environment variables. Nothing secret is committed or written into artifacts.
- Every task has exactly one acceptance file.

Acceptance template:

```yaml
task: <task-id>
repo: <repo-name>
branch: <branch-name>
specs:
  - <app>/frontend/tests/e2e/<spec-name>.spec.ts
  - <app>/backend/tests/integration/<test-file>.py
pass_criteria:
  - every listed spec passes
  - zero skipped tests
  - no browser console errors on the changed pages
max_skips: 0
evidence:
  junit: required
  screenshots: changed pages
  traces: on failure
```

## 4. Evidence contract per run

Each run writes one directory, `runs/<run-id>/`:

- `meta.json`: commit SHA, lane ID, image version, golden fingerprint, frontend bundle hash (sha256 of the output tree), start and end times, runner version, retry count.
- `junit.xml`: results of every spec and test.
- `screenshots/`: captured on failure and for pages named in the acceptance file.
- `traces/`: Playwright trace archives, on failure or first retry.
- `logs/`: app, worker and browser logs.
- `EXIT_CODE`: written last, by a wrapper that uses a shell `trap`, so it exists even when the runner crashes.

Anti-silent-success check. A run is PASS only if all of these hold:
1. `EXIT_CODE` exists and is `0`.
2. `junit.xml` exists and contains at least one test.
3. Skipped count is within `max_skips`.
4. `meta.json` commit equals the requested commit.
5. Golden fingerprint and image version are recorded.

Anything else is FAIL or INCONCLUSIVE, and the report says which check failed. A missing marker is never treated as success.

## 5. Playwright rules

- Wait for selectors and conditions (`expect(locator).toBeVisible()`). Never use fixed sleeps. One past audit lost 180 seconds to two fixed 90-second waits.
- Log in through the API (set the session cookie or token), then navigate. Do not drive the login form in every test.
- Base URL comes from an environment variable that points at the lane URL.
- Shared memory: run the container with `--shm-size=1g`, or launch Chromium with `--disable-dev-shm-usage`.
- Under dropped capabilities Chromium's sandbox cannot start. Use `--no-sandbox` only inside this isolated container, never on a host.
- Budget 0.5 to 1 GB of RAM per browser per lane.
- Record retries in `meta.json`. A test that passes only on retry is reported as flaky, not as a clean pass.

## 6. Frontend build parity

Goal: tests exercise exactly what production ships.

- One lockfile per frontend package.
- Pin the runtime version (a version file plus the `engines` field).
- Install with a frozen lockfile everywhere (for example `npm ci` or `pnpm install --frozen-lockfile`).
- CI builds the frontend, so build breakage is caught before merge.
- Every builder (CI, DEV_SERVER, release) runs the same build script and recipe.
- The test build uses an explicit test env file. Refuse the developer's local env file, because it bakes in URLs and keys.
- Ship the whole output directory plus the generated HTML shell. Do not ship single files.
- Record the bundle hash in `meta.json` and in the report.

For Frappe, Django or Rails-style apps, the same rules apply: the frontend bundle is built by the framework's asset pipeline, and the test build reads its own env file.

## 7. Workflow: test a feature branch

1. DEV_SERVER: confirm the branch commit is pushed. Run static, lint, typecheck and no-DB unit tests. Stop on failure.
2. DEV_SERVER: build the frontend with the shared recipe and record the bundle hash.
3. Call `probe` on TEST_DEVICE. If it is down, report that and stop. Do not fall back.
4. `lane-up` for the branch if no lane exists. The dispatcher compares the golden fingerprint with BASE_ENV. If BASE_ENV changed, it rebuilds golden first. Running lanes keep their data until reset.
5. `sync`: upload changed code through the pack path and ship the frontend output. Run migrations only if schema or patch files changed.
6. `test`: run the specs named in the acceptance file. Use `start`, then poll `status`.
7. `artifacts`: fetch `runs/<run-id>/` and apply the anti-silent-success check from section 4.
8. Read `junit.xml` and screenshots. Report PASS, FAIL or INCONCLUSIVE with run ID, commit, lane, image version and golden fingerprint.
9. On failure, fix in the DEV_SERVER worktree and return to step 1. Run `reset` (copy golden back) before the next run if the lane state is dirty.
10. When the branch is finished, `lane-down` through the dispatcher. Only items the dispatcher created are removed, and the agent notes each removal in one line.
