---
description: Manage the list of topics to watch for in Slack channels. Use when the user wants to add, remove, or list their watched topics. Topics can be keywords, phrases, or semantic descriptions.
---

# Topic Management

The user wants to manage their watchdog topic list stored in `~/.slack-watchdog-topics.json`.

## File format

```json
{
  "topics": [
    {
      "name": "GPU cluster",
      "keywords": ["GPU", "A100", "compute", "cluster", "CUDA", "out of memory", "OOM"],
      "semantic": "anything about compute resources, GPU availability, or cluster maintenance"
    },
    {
      "name": "paper deadlines",
      "keywords": ["deadline", "submission", "camera-ready", "rebuttal", "NeurIPS", "ICML", "ACL"],
      "semantic": "conference submission deadlines or paper milestones"
    }
  ],
  "channels": ["#lab-general", "#research-updates"],
  "notify_channel": "#my-notifications"
}
```

## Behavior

When the user says **"add topic"** or similar:
1. Ask what topic they want to track (if not provided via $ARGUMENTS)
2. Generate relevant keywords AND a semantic description
3. Read the existing file, append the new topic, write it back
4. Confirm what was added

When the user says **"remove topic"**:
1. List current topics with numbers
2. Remove the one they specify
3. Write the updated file

When the user says **"list topics"** or **"show topics"**:
1. Read the file and display all topics with their keywords and semantic descriptions

When the user says **"set channels"**:
1. Use the Slack MCP tool `slack_list_channels` to show available channels
2. Let the user pick which channels to monitor
3. Update the config file

$ARGUMENTS contains the user's input after the command name.
