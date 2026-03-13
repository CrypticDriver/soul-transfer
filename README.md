# Soul Transfer (夺舍)

An OpenClaw skill for backing up and restoring agent workspaces across instances.

## What it does

- **Backup**: Export workspace (memory, config, credentials, skills) to a Git repo
- **Restore**: Clone backup into a new OpenClaw instance and rebuild runtime state
- **Automate**: Cron templates for periodic backups

## Install

```bash
openclaw skills install soul-transfer.skill
```

Or copy `skills/soul-transfer/` into your OpenClaw workspace.

## Usage

The skill triggers automatically when you say things like:
- "backup my workspace"
- "restore from backup"
- "migrate to new instance"
- "夺舍"

## Files

```
soul-transfer/
├── SKILL.md                  — Full backup/restore procedure
├── scripts/
│   └── soul-backup.sh        — One-click backup script
└── references/
    └── cron-templates.md      — Cron job templates for automation
```

## License

MIT
