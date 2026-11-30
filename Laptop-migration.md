# Move to another laptop

The reusable skill is [recreate-local-setup](https://github.com/akmenon1996/local-agent-setup-guide/blob/main/skills/recreate-local-setup/SKILL.md). Install that folder using your agent's documented skills mechanism, start a new chat, and ask:

> Use $recreate-local-setup to rebuild my setup on this laptop.

The skill includes a [migration checklist](https://github.com/akmenon1996/local-agent-setup-guide/blob/main/skills/recreate-local-setup/references/migration.md). It inspects the destination hardware, selects a compatible local model, restores private memory separately, reconnects agents, verifies real inference and dashboard tracking, and updates old paths and schedules.

## Bring three separate things

| Item | Where it comes from |
| --- | --- |
| Reusable code and guidance | This repository |
| Actual work memory | Your verified private vault backup |
| Prior usage and review history, if wanted | Your separate private ledger backup |

The public repository cannot restore personal memory it does not contain. Keep backups private and preserve existing destination files when merging. Avoid copying credentials, old absolute paths, LaunchAgents or schedules blindly. Check for existing account-level automations before recreating them.

The old laptop's model is a baseline, not a requirement. Reassess RAM, architecture, runtime and practical context on the new machine. Keep a recovery path until the new setup passes actual memory, coding and dashboard validation.
