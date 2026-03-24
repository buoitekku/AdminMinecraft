# Server Update Procedure

## Purpose
Safely update the Minecraft server jar using staged artifacts and reversible symlink switching.

## When to use
- Planned version upgrade
- Security or bugfix server release

## Prerequisites
- Maintenance window announced
- Staged jar in configured server staging directory
- Fresh backup completed

## Ordered procedure
1. `./scripts/mc-preflight`
2. `./scripts/mc-healthcheck`
3. `./scripts/mc-backup`
4. Place new jar in `$MC_STAGING_SERVER_DIR`.
5. Run `./scripts/mc-update-server`.
6. Run `./scripts/mc-restart`.
7. Monitor with `./scripts/mc-tail-log` for at least 10 minutes.

## Validation steps
- `./scripts/mc-status` shows active service.
- Startup logs indicate expected version.
- No repeated severe errors in logs.
- Player login/basic world interaction succeeds.

## Rollback / fallback guidance
- Repoint `releases/current` to previous jar and restart.
- If rollback also fails, stop service and inspect config/plugin compatibility.

## Common failure patterns
- Updating jar without plugin compatibility review.
- Skipping backup before version jump.
- Multiple jar files in staging with unclear target.
