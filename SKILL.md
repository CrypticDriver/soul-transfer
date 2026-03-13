---
name: soul-transfer
description: "Backup and restore an OpenClaw agent's full workspace (memory, config, credentials, skills, cron jobs) to/from a Git repository. Use when: migrating to a new instance, disaster recovery, setting up a fresh machine, the user says 'backup', 'restore', 'migrate', 'transfer', '夺舍', '还魂', or 'soul transfer'. Also use for periodic backup setup and backup verification."
---

# Soul Transfer (夺舍)

Agent workspace migration between OpenClaw instances via Git.

## Concepts

- **Soul** = workspace files (memory, identity, skills, frameworks)
- **Body** = OpenClaw instance (runtime, config, cron jobs)
- **Backup repo** = Git repository holding the soul
- **Transfer** = clone soul into new body, restore config, rebuild runtime state

## Backup Procedure

### 1. Ensure Git remote is configured

```bash
cd /home/ubuntu/.openclaw/workspace
git remote get-url origin || git remote add origin https://<token>@github.com/<owner>/<repo>.git
```

### 2. Export current OpenClaw config

Save a copy of the live config for future restoration. This file contains channel tokens, API keys, and guild settings that are NOT in the workspace files.

```bash
# Use gateway config.get to dump current config
# Save as clawdbot-config.json in workspace root
```

Key: use `gateway config.get` tool, extract the `parsed` object, write to `clawdbot-config.json`.

### 3. Commit and push

```bash
git add -A
git commit -m "backup: $(date +%Y-%m-%d_%H%M)"
git push origin master
```

### 4. Verify backup

```bash
git log --oneline -1
git diff --stat HEAD~1
```

### Backup cron (automated)

Set up a recurring cron job for automatic backups:

```
cron add:
  name: "Memory Backup"
  schedule: { kind: "cron", expr: "0 */6 * * *", tz: "UTC" }
  sessionTarget: "isolated"
  payload: agentTurn with backup instructions
  delivery: none
```

## Restore Procedure (夺舍 Checklist)

Execute these steps in order. Do not skip step 5 — it is the most commonly forgotten step.

### Step 1: Clone the backup repo

```bash
git clone https://<token>@github.com/<owner>/<repo>.git /tmp/soul-backup
```

### Step 2: Audit contents

Before restoring, review what's in the repo:

```bash
find /tmp/soul-backup -type f | wc -l
cat /tmp/soul-backup/IDENTITY.md
```

Identify sensitive files: `.vercel_token`, `test-*.py`, anything with hardcoded credentials.

### Step 3: Restore workspace files

```bash
mkdir -p /home/ubuntu/.openclaw/workspace/memory
# Copy core files
cp /tmp/soul-backup/{IDENTITY,USER,SOUL,MEMORY,AGENTS,HEARTBEAT,NOW,SESSION-STATE}.md /home/ubuntu/.openclaw/workspace/
cp /tmp/soul-backup/heartbeat-state.json /home/ubuntu/.openclaw/workspace/
# Copy memory logs
cp -r /tmp/soul-backup/memory/* /home/ubuntu/.openclaw/workspace/memory/
# Copy skills and frameworks
cp -r /tmp/soul-backup/skills /home/ubuntu/.openclaw/workspace/
cp /tmp/soul-backup/{sub-agent-strategy,judgment-framework,evolution-log}.md /home/ubuntu/.openclaw/workspace/ 2>/dev/null
cp /tmp/soul-backup/judgment-record.json /home/ubuntu/.openclaw/workspace/ 2>/dev/null
```

### Step 4: Scrub hardcoded credentials from markdown files

```bash
# Scan for credential patterns
grep -rl 'ghp_\|AKIA[0-9A-Z]\|sk-[a-zA-Z0-9]' /home/ubuntu/.openclaw/workspace/ \
  --include='*.md' --include='*.json' 2>/dev/null

# Replace found credentials with [REDACTED]
# Keep historical references in daily logs if they are already inactive
```

Do NOT scrub `clawdbot-config.json` — it contains credentials needed for step 5.

### Step 5: Restore OpenClaw config (⚠️ CRITICAL — do not skip)

This is the step that connects channels, API keys, and runtime settings. Without it, all channels remain disconnected.

Read `clawdbot-config.json` from the backup. Extract:

- **Channel tokens** (Discord bot token, Telegram token, etc.)
- **Channel settings** (guilds, allowlists, DM policies, actions)
- **API keys** (web search, etc.)
- **Tool settings** (exec security level)
- **Environment variables**

Apply via `gateway config.patch`. Example for Discord:

```json
{
  "channels": {
    "discord": {
      "enabled": true,
      "token": "<from clawdbot-config.json>",
      "groupPolicy": "allowlist",
      "guilds": { ... },
      "dm": { ... },
      "actions": { ... }
    }
  },
  "tools": {
    "web": { "search": { "apiKey": "<from clawdbot-config.json>" } },
    "exec": { "security": "full" }
  }
}
```

After patching, OpenClaw restarts automatically. Verify with `openclaw status` — channels should show connected.

### Step 6: Rebuild cron jobs

Cron jobs are runtime state, NOT stored in git. Rebuild from memory or documented list.

Common jobs to restore:

| Job | Schedule | Purpose |
|-----|----------|---------|
| Memory Backup | `0 */6 * * *` | Push workspace to git |
| Nightly Optimization | `0 19 * * *` (UTC) | Memory review, cleanup |
| Moltbook Daily | `0 2 * * *` (UTC) | Community scan |

Use `cron add` for each. See references/cron-templates.md for ready-to-use job definitions.

### Step 7: Verify and clean up

```bash
# Verify channel connectivity
openclaw status

# Delete temp clone
rm -rf /tmp/soul-backup

# Delete BOOTSTRAP.md if present
rm -f /home/ubuntu/.openclaw/workspace/BOOTSTRAP.md

# Commit restored state
cd /home/ubuntu/.openclaw/workspace
git add -A && git commit -m "夺舍完成: $(date +%Y-%m-%d_%H%M)"
```

### Step 8: Log the event

Record the transfer in today's daily log with timestamp, file count, and any issues encountered.

## Common Pitfalls

1. **Skipping config restore** — Workspace files restore memory but NOT channel connections. `clawdbot-config.json` → `config.patch` is mandatory.
2. **Over-scrubbing credentials** — Don't scrub `clawdbot-config.json` itself; it's needed for config.patch. Only scrub credentials from markdown/log files.
3. **Forgetting cron rebuild** — Cron is runtime state, not in git.
4. **Old vs new config schema** — Use `config.schema.lookup` to verify field names before patching. OpenClaw versions may rename fields.
5. **Git remote not configured** — New instance has no remote; configure before first backup push.

## Backup Health Check

Run periodically to verify backup integrity:

```bash
cd /home/ubuntu/.openclaw/workspace
# Check remote is configured
git remote -v
# Check last push time
git log --oneline -1
# Check for uncommitted changes
git status --short
# Verify clawdbot-config.json exists and has channel tokens
grep -c '"token"' clawdbot-config.json
```
