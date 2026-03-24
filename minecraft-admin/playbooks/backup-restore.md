# Backup and Restore Playbook

## Purpose
Provide safe and repeatable procedures for backup creation, retention, and restore.

## When to use
- Routine backups
- Pre-change protection
- Disaster recovery / corruption recovery

## Prerequisites
- Paths configured correctly
- Adequate free disk
- Service control permission

## Ordered procedure
### Backup
1. `./scripts/mc-preflight`
2. `./scripts/mc-backup`
3. Validate archive exists and metadata file created.
4. Confirm retention pruning behaved as expected.

### Restore (guarded)
1. Notify users and stop server: `./scripts/mc-stop`.
2. Verify target archive path.
3. Run `./scripts/mc-restore /absolute/path/to/backup.tar.zst`.
4. Start server: `./scripts/mc-start`.
5. Validate world integrity/log cleanliness.

## Validation steps
- Backup: archive integrity test passes (`tar --test-label`/extract list).
- Restore: server boots and relevant worlds load without new read errors.
- Backup freshness and retention count align with policy.

## Rollback / fallback guidance
- `mc-restore` creates a pre-restore snapshot; use it to undo bad restore outcomes.
- If restored state is still bad, choose an older known-good archive.
- If repeated failure, keep service stopped and escalate.

## Common failure patterns
- Restoring while service is still running.
- Restoring wrong environment/season event world data.
- Running out of disk during extract.
