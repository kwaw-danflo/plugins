---
description: Set up or manage recurring Slack monitoring. Use when the user wants to configure automated, periodic checking of their Slack channels for watched topics.
---

# Watch Mode Setup

Help the user configure periodic monitoring of their Slack channels.

## How monitoring works

Claude Code doesn't run in the background, so "watching" means creating a setup the user can trigger easily:

### Option 1: Quick re-check command
Remind the user they can run `/slack-watchdog:check` anytime for an instant scan.

### Option 2: Cron-based monitoring (recommended for automation)
Help the user set up a cron job or launchd task that:
1. Runs `claude --print "Run /slack-watchdog:check last 30 minutes and DM me a summary"` on a schedule
2. Sends results to their Slack DM or a personal channel

Generate the appropriate cron entry based on their preferred frequency:
- Every 30 minutes: `*/30 * * * *`
- Every hour: `0 * * * *`  
- Three times a day: `0 9,13,17 * * *`

### Option 3: Git hook integration
If the user works in a repo, suggest a post-commit or pre-push hook that runs a quick channel check so they catch relevant messages during natural work breaks.

## Setup steps

1. Ask the user which approach they prefer
2. For cron: generate the crontab entry and walk them through `crontab -e`
3. For manual: confirm their topic and channel config looks good
4. Run a test check to verify everything works

$ARGUMENTS may specify a preference like "every hour" or "cron".
