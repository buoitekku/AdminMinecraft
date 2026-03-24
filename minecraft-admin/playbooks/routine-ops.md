# Routine Operations Playbook

## Purpose
Define daily/weekly operational hygiene for stable Minecraft service.

## When to use
- Daily checks
- Weekly maintenance windows
- Before/after high-risk changes

## Prerequisites
- Repository configured
- systemd units installed
- Backup timer enabled (recommended)

## Ordered procedure
### Daily
1. `./scripts/mc-status`
2. `./scripts/mc-healthcheck`
3. `./scripts/mc-tail-log`
4. Confirm latest backup exists and is recent.

### Weekly
1. `./scripts/mc-preflight`
2. `./scripts/mc-disk-report`
3. Validate retention behavior and prune anomalies.
4. Review plugin inventory for pending security fixes.
5. Run controlled restart during maintenance window.

### Monthly (recommended)
1. Test restore in a non-production path/host.
2. Review service user permissions and sudoers whitelist.
3. Update documentation and plugin inventory.

## Validation steps
- Healthcheck green.
- Backup recency within policy.
- No unchecked WARN/ERROR patterns in recent logs.
- Disk and inode usage healthy.

## Rollback / fallback guidance
- If restart causes instability, revert latest change and restart again.
- If health degrades after housekeeping, halt additional actions and investigate logs.

## Common failure patterns
- Skipping log review because service is “running”.
- Missing backup verification.
- Large plugin drift without inventory updates.
