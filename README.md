# Discord Rule Stress Test

Finds loopholes, vague wording and gaps in server rules, then rewrites the weak ones.

A skill for Claude. It works with pasted or exported text, so no bot is required.

**Created by [infamouskun](https://linktr.ee/infamouskun)**

## Features

- Tests rules against realistic edge cases
- Rates each weakness by severity
- Returns a clean rule set ready to paste

## Install

### Claude on the web or desktop

1. Download [discord-rule-stress-test.zip](discord-rule-stress-test.zip) from this repository. Do not unzip it.
2. In Claude, open **Plugins › Add › Upload plugin** and choose the file. Some organizations show **Customize › Skills** instead.
3. Turn the skill on.

### Claude Code

Unzip `discord-rule-stress-test.zip` into `~/.claude/skills/`.

## What's new in 1.1.0

- Checks common failing rules first, including age limits below Discord's minimum of 13
- Output fits Discord: no tables, and long text is split at the 2,000-character limit

## Try it

> Find the loopholes in these server rules.

Then paste the messages, notes or rules you want Claude to work from.

## Responsible use

- Check important changes against Discord's current Terms of Service and Community Guidelines.
- Share only messages you are allowed to share, and remove private details first.

This is an independent project. It is not affiliated with or endorsed by Discord or Anthropic.

## Links

More from the creator: [linktr.ee/infamouskun](https://linktr.ee/infamouskun)
