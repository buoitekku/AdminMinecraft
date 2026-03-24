# minecraft-admin

A small, production-minded operations repository for running a Minecraft server on Linux with **controlled automation**.

## Purpose

This repository gives operators and AI agents (Codex CLI) a clear, auditable way to manage a Minecraft server through fixed scripts and runbooks, instead of ad-hoc root shell usage.

## Philosophy: Codex as operator, not unrestricted root

- Codex should act like a disciplined SRE/operator.
- Operational actions should flow through `./scripts/*` and `Makefile` targets.
- Changes should be reproducible, logged, and reviewable.
- Root is not assumed; service-level operations are preferred.
- Risky operations (restore, updates) require guardrails and backups.

## Target environment

- Ubuntu LTS (22.04/24.04 style layout)
- Dedicated service account: `minecraft:minecraft`
- `systemd` for lifecycle management
- Typical host paths rooted at `/opt/minecraft`

## Expected real server layout (example)

```text
/opt/minecraft/
  server/                  # active runtime directory (cwd for java)
    server.jar -> ../releases/current/server.jar
    plugins/
    world/
    world_nether/
    world_the_end/
    logs/
  releases/
    minecraft-server-1.21.5.jar
    minecraft-server-1.21.6.jar
    current/               # symlink target for active release
  backups/
  staging/
    server/
    plugins/
```

These paths are configurable via `configs/paths.conf`.

## Initialize

1. Copy template env file and edit it:
   ```bash
   cp configs/env.example .env
   ```
2. Adjust `configs/paths.conf` for your host.
3. Review `configs/backup.conf` retention and disk thresholds.
4. Run preflight checks:
   ```bash
   make preflight
   ```

## Configuration files

- `configs/paths.conf`: canonical paths + service identity.
- `configs/backup.conf`: retention + backup safety thresholds.
- `.env` (from `configs/env.example`): local overrides and optional RCON settings.

## Common operations

Use either scripts directly or `make` wrappers.

```bash
make status
make health
make start
make stop
make restart
make backup
make logs
make disk
make update-server
make update-plugins
```

## systemd integration

Starter units are in `systemd/`.

1. Adapt `systemd/minecraft.service` user/group/paths/java command.
2. Install units:
   ```bash
   sudo cp systemd/minecraft.service /etc/systemd/system/
   sudo cp systemd/minecraft-backup.service /etc/systemd/system/
   sudo cp systemd/minecraft-backup.timer /etc/systemd/system/
   sudo systemctl daemon-reload
   sudo systemctl enable --now minecraft.service
   sudo systemctl enable --now minecraft-backup.timer
   ```
3. Verify:
   ```bash
   systemctl status minecraft.service
   systemctl list-timers minecraft-backup.timer
   ```

## Backup and restore model

- `mc-backup` creates timestamped `.tar.zst` archives with metadata and retention pruning.
- Backup scope: worlds + plugins + selected config/log artifacts.
- `mc-restore` is intentionally guarded:
  - requires explicit backup file argument,
  - refuses to run if service is active,
  - validates archive before extraction,
  - creates pre-restore safety snapshot.

See `playbooks/backup-restore.md` before first restore.

## Safety model

- Always run `make preflight` and `make health` before risky operations.
- Always take a backup before update/restore/plugin change.
- Avoid manual edits in live server directories during runtime.
- Preserve world integrity over uptime if there is corruption risk.

## Recommended sudoers whitelist concept

Do **not** grant unrestricted sudo.

Example concept (adapt to your policy): allow operator group to run only:

- `systemctl start|stop|restart|status minecraft.service`
- `systemctl start|status minecraft-backup.service`
- `journalctl -u minecraft.service`
- this repo's scripts under fixed path (if needed)

Implement with explicit command whitelists in `/etc/sudoers.d/minecraft-admin` after security review.

## Example operational flows

### Graceful restart

1. `make health`
2. `make restart`
3. `make status`
4. `make logs`

### Backup now

1. `make preflight`
2. `make backup`
3. Confirm newest archive in backup path.

### Server update

1. Stage jar in `$MC_STAGING_SERVER_DIR`
2. `make backup`
3. `make update-server`
4. `make restart`
5. Validate logs/health

### Restore scenario

1. Stop service (`make stop`)
2. `./scripts/mc-restore /path/to/backup.tar.zst`
3. `make start`
4. Validate chunks/world join behavior

### Troubleshooting

1. `make status`
2. `make health`
3. `make logs`
4. Follow `playbooks/incident-response.md`

## Repository map

- `scripts/` executable operational entrypoints
- `playbooks/` operator procedures
- `docs/` architecture + templates
- `systemd/` service and timer units
- `configs/` shared configuration
- `state/` local state markers/check files

## Special variant: All the Mons (ATMons) deployment

This repository now includes a profile and deployment flow for **All the Mons - ATMons**.

Profile/config files:
- `configs/profiles/atmons.conf`
- `.env` with `MC_PROFILE_CONF=/opt/minecraft-admin/configs/profiles/atmons.conf`

### Known pack requirements snapshot (checked 2026-03-24)
- Minecraft version: **1.21.1**
- Loader: **NeoForge**
- Server artifact: `ServerFiles-*.zip` from the CurseForge Files tab

### ATMons deployment flow
1. Put `ServerFiles-*.zip` into `$MC_STAGING_SERVERPACK_DIR`.
2. Ensure service is stopped: `make stop`.
3. Run guarded deployment: `make deploy-atmons`.
4. Start and validate:
   - `make start`
   - `make health`
   - `make logs`

### ATMons mod updates
- Stage jars under `$MC_STAGING_DIR/mods`
- Run `make update-mods`
- Restart and validate logs

See `playbooks/atmons-deployment.md` for full procedure.
