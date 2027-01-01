# CPU Worker Boundary

## Purpose
Define the execution contract for CPU-oriented batch work. This repository does not provision production workers.

## Worker contract
A future worker must register a stable worker ID, software version, OS/architecture, capability set, concurrency limit and resource ceilings. Heartbeats must include health, free capacity and lease renewal. Workers must support drain, revoke and offline transitions.

## Job execution
Accept only versioned JobIntent/TaskRequest payloads. Validate schema, size, timeout, CPU/memory/disk ceilings and allowed operation before execution. Use an idempotency key and return TaskResult with exit status, timestamps, artifact manifest and SHA-256 checksums.

## Security
- Public pull requests run only on ephemeral GitHub-hosted runners.
- Never register a production self-hosted runner to this public repository's PR workflow.
- Do not store cloud keys, SSH private keys or production tokens in Git.
- Production cloud access must use short-lived, narrowly scoped OIDC federation after trust-policy review.

## Current status
The bootstrap CI workflow is repository validation only. No production CPU worker, registry, dispatcher or job API is claimed as deployed.

## Registry persistence

The first additive registry schema now exists in the Cloudflare D1 database bound to the Control Plane:
- worker identity and state in `compute_workers`;
- capability membership in `compute_worker_capabilities`;
- lease lifecycle in `compute_worker_leases`;
- append-only lifecycle evidence in `compute_worker_events`.

The schema is deployed and its constraints were verified with live D1 negative probes. This does not yet provide a worker-facing API, heartbeat receiver, lease renewal endpoint or production CPU worker. The CPU worker remains unprovisioned until the API and worker authentication model are implemented and tested.

## Worker identity credentials

Migration 0002 adds a per-worker credential table that stores SHA-256 hashes, not raw tokens, and permits one active credential per worker. No credentials are issued yet; worker heartbeat authentication remains a required implementation step.

## Authentication foundation

CLOUD-COMPUTE now contains tested helpers for strict GitHub Actions OIDC verification and per-worker token generation/hash verification. These helpers are not yet integrated into the deployed Control Plane. Worker registration, heartbeat and credential-rotation endpoints remain pending; no credentials have been issued.



## Host presence and Runner separation

Cloud-Compute Worker Registry production now stores host boot ID, monotonic heartbeat sequence, agent version, bounded health and a 120-second host-presence expiry. [UBUNTU-TIME](https://github.com/SYMBIOTYC/UBUNTU-TIME) sends host heartbeats every 30 seconds and stages credential renewal at day 20 of the 30-day credential lifetime.

The host-presence lease is separate from a per-job compute lease:
- expired host presence prevents new compute jobs being assigned;
- it does not stop, restart or replace the host OS, user desktop, databases, containers or integrations;
- Runner lifecycle is independent from persistent host lifecycle.

[UBUNTU-RUNNER](https://github.com/SYMBIOTYC/UBUNTU-RUNNER) uses disposable GitHub-hosted VMs for CI and administrative work only. Do not register these ephemeral jobs as the user's persistent VPS.

The Registry API and D1 migration 0005 are deployed; production E2E #53126100175 passed. A real persistent Ubuntu host and CPU worker pool are still not provisioned or enrolled.
