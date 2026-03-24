# Architecture

## Overview
`minecraft-admin` separates **operations intent** (runbooks/docs) from **execution entrypoints** (scripts) and host integration (`systemd`).

## Layout and trust boundaries
- `scripts/`: approved operational actions; primary automation boundary.
- `configs/`: explicit variable surface; host-specific but inspectable.
- `configs/profiles/`: optional workload-specific overlays (e.g., ATMons).
- `playbooks/`: procedural control plane for humans/agents.
- `systemd/`: service lifecycle delegated to host init system.
- `state/`: local markers only; no sensitive secrets tracked.

## Why Codex should operate through scripts
- Determinism: consistent behavior across runs.
- Auditability: easier review than improvised shell history.
- Guardrails: critical checks centralized (preflight, backup, stopped-service checks).
- Least privilege: scripts can map to narrow sudoers whitelists.

## Operational pattern
1. Preflight + health checks.
2. Backup before risky actions.
3. Perform one change at a time.
4. Validate with status/log/health.
5. Document outcome.
