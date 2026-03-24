# ATMons Notes

This repo includes an ATMons profile designed for controlled deployments.

## Why a dedicated profile?
ATMons is a NeoForge modpack with a larger and more complex runtime than a plugin-only server. The profile adds:
- Java major version floor checks
- extra backup scope for mod/config directories
- dedicated server-pack staging location

## Operator checklist
- Keep `.env` profile pointer set.
- Deploy from one server-pack zip at a time.
- Always backup before applying a new server pack.
- Preserve world directories during pack sync unless you are intentionally restoring.
