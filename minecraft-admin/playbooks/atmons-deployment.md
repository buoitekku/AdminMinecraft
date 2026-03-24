# ATMons Deployment Playbook (NeoForge 1.21.1)

## Purpose
Safe deployment and update process for the CurseForge modpack **All the Mons - ATMons** on Linux.

## When to use
- First deployment of ATMons server files
- Upgrading to a newer ATMons server pack release

## Prerequisites
- `MC_PROFILE_CONF` points to `configs/profiles/atmons.conf`
- ServerFiles zip downloaded from CurseForge and placed in staging
- Service control permissions
- Maintenance window active

## Ordered procedure
1. Run `./scripts/mc-preflight`.
2. Confirm service is stopped (`./scripts/mc-status` should not be active).
3. Place one `ServerFiles-*.zip` in `$MC_STAGING_SERVERPACK_DIR`.
4. Run `./scripts/mc-deploy-atmons`.
5. Start service with `./scripts/mc-start`.
6. Validate with `./scripts/mc-healthcheck` and `./scripts/mc-tail-log`.

## Validation steps
- Service stays active for at least 10 minutes after start.
- No repeated startup exceptions for missing mods/dependencies.
- `latest.log` shows successful NeoForge server initialization.

## Rollback / fallback guidance
- If startup fails, stop service and restore previous backup with `mc-restore`.
- If only a few mods fail, use `mc-update-mods` with a known-good staged set.
- If world load errors appear, stop server and run full restore workflow.

## Common failure patterns
- Java version too low for current ATMons build.
- Mixing client-only mods into server `mods/`.
- Deploying while server is still running.
- Leaving multiple `ServerFiles-*.zip` archives in staging.
