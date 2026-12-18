# Security and data handling

This reference covers the threat model and controls for a setup where a DEV_SERVER (always-on cloud VM) drives tests on a TEST_DEVICE (physical machine) and both hold copies of business data.

## Threat model

Assets: source code, secrets (API keys, integration credentials), and copies of production-like business data on DEV_SERVER and TEST_DEVICE.

Threats we design against:
- Public exposure of a bench, dispatcher, or database port.
- A compromised AI session or a bad command issuing arbitrary shell on TEST_DEVICE.
- Real-data copies leaving the machines by email, webhooks, payment or e-invoicing connectors, or telemetry.
- Real data persisting on a lost or stolen laptop, or in snapshots, logs, and artifacts nobody cleans up.
- Data reaching third parties through AI tooling (see the LLM section).

Out of scope: a fully compromised DEV_SERVER root account, which also compromises the control channel.

## Network

- Mesh VPN only. DEV_SERVER and TEST_DEVICE reach each other over the mesh. Nothing listens on a public interface.
- No public ports, no firewall or security-group changes. If a change seems necessary, stop and ask.
- Verify the path after setup: check whether the peer connection is direct or relayed. A relayed path works but is slow, and large dump transfers will show it. Record the path type in the decision log.
- Clone benches and any web UI are never exposed over plain HTTP or public virtual hosts. Access is through the mesh only, over TLS or an SSH tunnel.

## SSH forced-command design

- One key, one command. Each key is bound to a single forced-command entry script in the authorized keys file, with `no-pty,no-port-forwarding,no-agent-forwarding,no-X11-forwarding` set. No interactive shell is granted.
- The entry script parses `SSH_ORIGINAL_COMMAND` into a verb and arguments. Verbs come from a fixed allowlist (for example: probe, start, heartbeat, cancel, status, logs, artifacts, put-base, put-pack, metrics, and the lane verbs lane-up, sync, test, reset, lane-down, renew). Unknown verbs are rejected.
- Each token is checked against a strict regex matched to its type (job ID, lane name, fingerprint, path segment). No eval, no shell interpolation of arguments.
- Length caps on every argument and on total command length.
- Uploads are read from stdin with a byte cap, written only under a confined directory, and the cap is enforced while reading, not after.
- Archive extraction rules: reject absolute paths, `..` segments, device files, and symlinks that resolve outside the target directory. Extract into an empty staging directory and move into place only after validation.
- No rsync or rrsync. A second parser widens the attack surface. Code sync reuses the same pack-upload path as everything else.
- Do not rely on the allowlist to contain a shell. A verb list that includes bash or sh is cosmetic, because the command can run anything the user can run. The real boundary is the container (next section). Say this in the design docs so nobody assumes otherwise.
- The forced command is the only entry point. Limits and checks are enforced on the TEST_DEVICE side, not by dispatcher configuration that DEV_SERVER could change.

## Container boundary (the real boundary)

- Rootless Podman or Docker, with no root daemon and no sudo needed on TEST_DEVICE.
- Network `none` for any bench holding real data. Browser sidecars share the pod's namespace and get no external network either.
- All capabilities dropped; `no-new-privileges` set; user namespace remapped (rootless).
- Memory and CPU caps per container, sized to the device (see the resource sizing reference). Browsers need more shared memory: in a pod, containers share the pod's IPC namespace, so set `--shm-size=1g` on `podman pod create` (a per-container flag has no effect), or launch the browser with `--disable-dev-shm-usage`. Under cap-drop ALL, the browser may need `--no-sandbox`; accept this only because the container is the sandbox.
- Writable paths limited to named volumes for that lane.
- No published ports. All access to a lane goes through the forced-command verbs, which `podman exec` into the pod; the browser sidecar reaches the app over the pod's loopback.

## Data egress inventory and gating

Every path by which data can leave a machine is listed in one table, with a gate for each:

| Path | Gate | Default |
|---|---|---|
| Sending the base DB to a remote host | `SEND_BASE_DB` flag | off |
| Outbound email | muted in hardened copies | muted |
| Scheduler and background jobs | paused in hardened copies | paused |
| Payment, e-invoicing, telephony, chat, notification, AI connectors | credentials blanked | blank |
| Screenshots and logs passed to an AI agent | recorded decision | see LLM section |
| Artifacts and reports shared outside the mesh | explicit per-item approval | no |

Rules:
- Every egress action logs bytes, the sha256 of the payload, and the destination.
- Dedupe by hash: a payload already sent is not resent without a logged reason.
- Egress feature flags default to off; turning one on is a recorded decision.

## Data at rest on TEST_DEVICE

Before any real data is copied, verify:
1. Full-disk encryption is enabled and the key is protected by a login secret, not stored in plain text beside the data. Check it; do not assume it.
2. The rootless container storage path sits on the encrypted volume.
3. Screen lock and auto-sleep are configured, and the device is kept awake only on AC power.

Retention:
- Keep only the latest golden copy of the base DB. It is a working copy, not a backup. Backups are a separate decision.
- Cleanup sweep: remove superseded golden copies, lane snapshots past their TTL, job logs, and artifacts that contain data. Run it on a schedule and on lane teardown.
- Lane idle TTL is short (24 hours or less) and needs an explicit renew.

## Hardening real-data copies (ordered)

Apply these in order. Each step is verified before the next.

1. Restore the dump into the lane's database.
2. Run migrations and any patch steps.
3. Mute outgoing email and disable email accounts.
4. Pause or disable the scheduler and background jobs.
5. Blank third-party integration credentials (payments, e-invoicing, telephony, chat, notifications, AI connectors).
6. Set the site host name to the lane's own local URL.
7. Set the admin password. Do this after the restore, because a restore overwrites it.
8. Verify: probe the outbound mail and connector settings and confirm they are inactive.
9. Clean shutdown, then snapshot or copy the datadir.

Step 3 through 5 are mandatory before any network is ever granted to a container. For Frappe, Django, or Rails-style apps, the equivalent is the app's own settings records for email accounts, scheduled jobs, and integration doctypes or models.

## LLM data flow (recorded decision)

When the AI agent reads screenshots, logs, or DB rows, that content is sent to the model provider. This is a data flow to a third party, not a local action. Treat it as a decision:
- Record who decided, when, and the scope (which data classes, which projects).
- Prefer redacted or synthetic fixtures for the agent's context where they serve the same purpose.
- Do not paste secrets into prompts. Secrets come from environment variables only.
- If the decision is revoked, the agent stops reading real-data artifacts and the decision log is updated.

## Anonymisation

Anonymisation is an option, not a default. Require it when:
- Data is shared with people outside the team or with third-party services.
- Data leaves the TEST_DEVICE for any network other than the mesh.
- Data classes include personal identifiers (contacts, addresses, bank details, tax IDs) and the test does not depend on their real values.

It may be skipped when data stays on the encrypted TEST_DEVICE and the agent sees only what the decision log allows. Anonymise by replacing values, not by deleting rows, so foreign keys and test assumptions still hold.

## Decisions to ask the user before the first real-data copy leaves DEV_SERVER

- Are real-data copies allowed to reach TEST_DEVICE at all?
- Is full-disk encryption verified on TEST_DEVICE, and who unlocks it?
- Is anonymisation required, and for which data classes?
- May the AI agent read screenshots and logs from real-data runs (data goes to the model provider)?
- Which integrations must be blanked, and which must stay muted or paused?
- What is the retention for golden copies, logs, and artifacts?
- Who may approve a network grant to a hardened container?
- Where is the decision log kept, and who reviews it?
