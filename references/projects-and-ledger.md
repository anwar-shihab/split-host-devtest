# Projects and the bench ledger

DEV_SERVER usually works on more than one project at a time. Each project has its own apps, framework version, base data and data rules. TEST_DEVICE must keep them apart, and every bench must leave a permanent record of why it existed and what it proved.

## 1. Project profiles

Each project gets one profile file on DEV_SERVER, next to the dispatcher config (for example `projects/<project>.conf`). The dispatcher refuses any job or lane without a valid `--project`.

| Key | Meaning |
|---|---|
| `PROJECT` | Short slug, `[a-z0-9-]`, used in every path, container name and label |
| `IMAGE` | Container image tag. One image per project and framework major version, e.g. `<project>-testbench:<major>` |
| `DATA_CLASS` | `real` (copies of business data) or `fictional` (seeded test data only) |
| `GOLDEN_SOURCE` | `base-env` (dump of BASE_ENV, real data) or `seed` (fresh site + project seed command) |
| `SEED_CMD` | For `seed` projects: the command that creates the fictional fixtures |
| `HARDEN` | Required `1` for `real`; optional for `fictional` |
| `SEND_BASE_DB` | Egress gate. Only meaningful for `real`; must be `0` for `fictional` (nothing real is ever sent) |
| `LANE_CAP`, `LANE_TTL_H` | Per-project lane limit and idle TTL, inside the device-wide cap |
| `BRANCH_MAP` | Which branches use which image when a project supports several framework versions |

Rules:

- Data rules travel with the project, not with the person asking. A `fictional` project's lanes never receive a real dump, even if one is at hand.
- Different framework major versions are different images and different golden copies, even in the same project.
- The device-wide lane cap still applies. Per-project caps only divide it.

## 2. Folder layout on TEST_DEVICE

Everything lives under one root owned by the unprivileged dispatcher user (shown as `RT_ROOT`):

```
RT_ROOT/
  projects/
    <project>/
      profile.json              copy of the project profile the device last received
      golden/
        <fingerprint>/          clean-shutdown datadir (+ golden.json: source, fingerprint, image digest, built_at)
        current -> <fingerprint>
      lanes/
        <lane-id>/
          lane.json             branch, commits, purpose, requester, created/last-used, golden fingerprint
          sync/                 last uploaded code pack (replaced on every sync)
          runs/<run-id>/        test output before it is fetched to DEV_SERVER
      jobs/
        <job-id>/               one-shot disposable jobs (same fields as lane.json)
  ledger/
    events.jsonl                device-side copy of every event (for forensics if DEV_SERVER is unreachable)
  tmp/                          transfers in progress; swept on start
```

Container and volume naming: `rt-<project>-<lane-id>` with labels `run-task.project=<project>`, `run-task.kind=lane|job|golden`, `run-task.owner=<id>`. Cleanup sweeps match on labels and never touch anything without them. Golden directories are replaced, never edited, and only `current` and the copy a running lane was made from are kept.

DEV_SERVER mirrors the layout for what comes back:

```
ARTIFACTS/<project>/<lane-or-job-id>/<run-id>/   results, screenshots, traces, summary.md, run.json
```

## 3. The bench ledger

**Problem it solves:** per-job logs and a registry that deletes entries at teardown can't answer "which benches existed last week, why, what was tested on them, and when were they removed?". The ledger can.

**Where:** an append-only JSON Lines file on DEV_SERVER (the source of truth), for example `ledger/benches.jsonl`, plus the device-side copy. Lines are never rewritten. Rotate by month, never delete. A generated human view (`BENCHES.md`: active, then torn down, newest first) is rebuilt from the ledger and never edited by hand.

**Events:**

| Event | Written when |
|---|---|
| `requested` | A job or lane is asked for, before routing |
| `routed` | The dispatcher decides where it runs (device or explicit `--local`) and why |
| `created` | The container is up and the site answers |
| `golden_rebuilt` | A project's golden copy is replaced (old and new fingerprint) |
| `synced` | Code or built assets are uploaded to a lane |
| `tested` | A test run finishes (spec or acceptance file, result, counts, artifacts path) |
| `reset` | A lane's data is put back to golden |
| `renewed` | A lane's TTL is extended |
| `failed` | Any step fails (step, exit code, short reason) |
| `torn_down` | Container and volumes are gone (reason, by whom: agent, TTL sweep, user) |

**Fields on every line:** `ts` (UTC), `event`, `project`, `id`, `kind` (`job`, `lane` or `golden`), `machine`, `purpose` (required free text: the feature, fix or question), `requested_by` (session or person), `branch`, `commits` (per app), `image` (tag and digest), `golden` (fingerprint), `data_class`. Event-specific fields are added on top (`spec`, `rc`, `passed`, `failed`, `artifacts`, `reason`).

**Rules:**

- `--why "<purpose>"` is mandatory. The dispatcher refuses a job or lane without a purpose and project.
- Every `created` must end in exactly one `torn_down` line, unless the bench is still active. A daily check lists `created` without `torn_down` that have no live container, and running containers with no `created` line, as drift to investigate.
- Teardown by a TTL sweep writes the event too, with `by: ttl-sweep`.
- Secrets, passwords and real record contents never go into the ledger. Spec names, counts and paths only.
- A test report quotes its ledger ids, so evidence can be traced back to the exact bench, commits and golden copy.

## 4. Queries the ledger must answer

```bash
# Active benches per project
jq -s 'group_by(.id)[] | select(map(.event) | index("torn_down") | not) | .[0] | {project,id,purpose}' benches.jsonl
# Everything tested for one branch
jq -c 'select(.event=="tested" and .branch=="<branch>") | {ts,id,spec,rc,passed,failed}' benches.jsonl
# Lifetime of each bench
jq -s 'group_by(.id)[] | {id: .[0].id, created: (map(select(.event=="created"))[0].ts), torn_down: (map(select(.event=="torn_down"))[0].ts)}' benches.jsonl
```

## 5. Adding a new project

1. Write the profile. Decide `DATA_CLASS` with the user. Never default a project to `real`.
2. Build its image for each framework major it supports, and verify it with a fake fixture.
3. Build its golden copy: from BASE_ENV (`real`, hardened) or from a fresh site plus `SEED_CMD` (`fictional`).
4. Run one measured pilot job. Check that the ledger lines and folder layout look right.
5. Add the project to the environment's private binding notes (paths, branches, test commands).
