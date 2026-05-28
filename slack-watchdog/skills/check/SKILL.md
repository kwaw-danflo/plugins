---
description: Check Slack channels right now for any mentions of your watched topics. Use when the user wants an immediate scan of recent messages.
---

# Check Channels Now

Scan the user's configured Slack channels for recent messages matching their watched topics.

## Steps

1. **Load config**: Read `~/.slack-watchdog-topics.json` to get the topic list and channel list. If the file doesn't exist, tell the user to run `/slack-watchdog:topics add` first.

2. **Fetch recent messages**: For each channel in the config, use the Slack MCP tool `slack_get_channel_history` to pull recent messages. If $ARGUMENTS contains a time range like "last 2 hours" or "today", use that. Default to the last 4 hours.

3. **Match messages against topics**: For each message, check:
   - **Keyword match**: Does the message contain any keywords from any topic?
   - **Semantic match**: Does the message content relate to any topic's semantic description? Use your judgment here — "we're running low on H100 hours" should match a "GPU cluster" topic even if none of the exact keywords appear.

4. **Report results**: Group matches by topic. For each match, show:
   - The topic name it matched
   - The channel and sender
   - A brief excerpt of the message (first ~100 chars)
   - Why it matched (keyword or semantic)

5. **If no matches**: Say so clearly. Mention what channels and time range were scanned.

6. **Offer to notify**: Ask if the user wants to be sent a DM summary via Slack using `slack_post_message`.

$ARGUMENTS may contain a time range or channel override.
