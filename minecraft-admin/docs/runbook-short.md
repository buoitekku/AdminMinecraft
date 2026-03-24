# Operator Cheat Sheet

## Quick checks
```bash
make status
make health
make logs
```

## Safe change sequence
```bash
make preflight
make backup
# perform one update action
make restart
make health
```

## Restore (guarded)
```bash
make stop
./scripts/mc-restore /absolute/path/to/backup.tar.zst
make start
make health
```

## If things look wrong
1. Stop restart loops.
2. Preserve logs and evidence.
3. Use `playbooks/incident-response.md`.
