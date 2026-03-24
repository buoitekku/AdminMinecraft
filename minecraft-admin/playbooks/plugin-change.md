# Plugin Change Playbook

## Purpose
Safely add, remove, or update plugins with compatibility awareness.

## When to use
- Introducing new plugin
- Updating existing plugin
- Removing unstable/insecure plugin

## Prerequisites
- Compatibility checked against server version
- Plugin artifact staged in `$MC_STAGING_PLUGINS_DIR`
- Backup completed

## Ordered procedure
1. `./scripts/mc-preflight`
2. `./scripts/mc-backup`
3. Review plugin inventory and dependency chain.
4. Stage plugin files (add/update/remove plan).
5. Run `./scripts/mc-update-plugins`.
6. Restart server: `./scripts/mc-restart`.
7. Observe logs: `./scripts/mc-tail-log`.

## Validation steps
- No classloading/dependency exceptions.
- Expected plugin enable messages appear.
- Gameplay features tied to plugin behave correctly.

## Rollback / fallback guidance
- Restore plugin directory from auto-created plugin backup.
- If instability persists, restore full backup.

## Common failure patterns
- Updating multiple high-impact plugins at once.
- Ignoring hard dependency requirements.
- Plugin jar name conflicts leaving stale versions active.
