# Slack Topic Watchdog

A Claude Code plugin that monitors Slack channels for topics you care about — built for grad students juggling research discussions across busy lab channels.

## What it does

You define a list of topics (e.g., "GPU cluster", "paper deadlines", "funding") and which Slack channels to watch. The plugin scans those channels and flags messages that match your topics — using both keyword matching and semantic understanding. So "we're almost out of A100 hours" matches your "GPU cluster" topic even without an exact keyword hit.

## Installation

```bash
claude plugin install /path/to/slack-topic-watchdog
```

Or for development:

```bash
claude --plugin-dir ./slack-topic-watchdog
```

On first use, you'll be prompted to authenticate with Slack via OAuth.

## Commands

| Command | What it does |
|---|---|
| `/slack-watchdog:topics add GPU cluster` | Add a new topic to watch |
| `/slack-watchdog:topics list` | Show all your watched topics |
| `/slack-watchdog:topics remove` | Remove a topic |
| `/slack-watchdog:topics set channels` | Pick which Slack channels to monitor |
| `/slack-watchdog:check` | Scan channels right now for topic matches |
| `/slack-watchdog:check last 2 hours` | Scan a specific time window |
| `/slack-watchdog:watch` | Set up recurring monitoring (cron, manual, etc.) |

## Configuration

Topics are stored in `~/.slack-watchdog-topics.json`. Here's an example:

```json
{
  "topics": [
    {
      "name": "GPU cluster",
      "keywords": ["GPU", "A100", "H100", "compute", "cluster", "CUDA", "OOM"],
      "semantic": "anything about compute resources, GPU availability, or cluster maintenance"
    },
    {
      "name": "paper deadlines",
      "keywords": ["deadline", "submission", "camera-ready", "NeurIPS", "ICML", "ACL"],
      "semantic": "conference submission deadlines or paper milestones"
    },
    {
      "name": "advisor meetings",
      "keywords": ["meeting", "1:1", "office hours", "sync"],
      "semantic": "scheduling or rescheduling advisor or committee meetings"
    }
  ],
  "channels": ["#lab-general", "#research-updates", "#ml-infra"],
  "notify_channel": "#my-notifications"
}
```

## How matching works

Each message is checked two ways:

1. **Keyword match** — Does the message contain any of your topic's keywords?
2. **Semantic match** — Claude reads the message and judges whether it's relevant to your topic's semantic description, catching things keywords would miss.

## Automating checks

Run `/slack-watchdog:watch` to set up a cron job that checks periodically and DMs you a summary. For example, checking every hour during work hours:

```
0 9-18 * * 1-5 claude --print "Run /slack-watchdog:check last 1 hour and DM me a summary"
```

## Requirements
- Slack workspace access with MCP integration approved by your admin
