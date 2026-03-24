# Incident Response Playbook

## Purpose
Provide a consistent process for stabilizing Minecraft service incidents while protecting world data.

## When to use
- Crash loops
- Startup failure after change
- Low disk warnings
- Java memory pressure / OOM
- Plugin exceptions breaking gameplay
- Suspicious world corruption symptoms

## Prerequisites
- Access to this repository and scripts
- Access to system journal and server logs
- Permission to stop/start service

## Ordered procedure
1. **Assess quickly**
   - `./scripts/mc-status`
   - `./scripts/mc-tail-log`
   - `./scripts/mc-disk-report`
2. **If crash loop is active, stop churn**
   - `./scripts/mc-stop`
3. **Capture evidence**
   - Save latest logs and `journalctl -u minecraft.service -n 200` output.
4. **Classify incident type**
   - Disk full/near full
   - Memory pressure (`OutOfMemoryError`, kill by OOM)
   - Plugin fault stack traces
   - Startup config or jar mismatch
   - Corruption indicators (chunk load failures, region I/O errors)
5. **Stabilize**
   - Low disk: free space safely outside live world first; enforce retention.
   - Memory: reduce load/plugins, verify Java flags, adjust RAM conservatively.
   - Plugin: move suspected plugin to staging quarantine and retry.
   - Startup: verify jar symlink and config consistency.
6. **Protect world data**
   - If filesystem is stable and server is stopped, run `./scripts/mc-backup`.
7. **Recover service**
   - `./scripts/mc-start`
   - Observe logs for 5-10 minutes.

## Validation steps
- `./scripts/mc-healthcheck` passes.
- No repeating severe stack traces in logs.
- TPS/latency complaints normalize.
- Disk headroom above configured minimum.

## Rollback / fallback guidance
- If issue started after update/plugin change, roll back that change first.
- If persistent world read errors occur, perform controlled restore from known-good backup.
- If cause unknown, keep server stopped and escalate rather than risking corruption.

## Common failure patterns
- Repeated auto-restart hides underlying fault.
- Updating jar and plugins simultaneously obscures root cause.
- Restoring while service still running causes data divergence.
- Ignoring disk pressure leads to incomplete saves and corruption.
