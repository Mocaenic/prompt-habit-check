# Prompt habit check

Did you fight with an AI, correct the same thing again and again, or tear up your whole setup? This skill looks back at those moments and shows what you could say differently next time. It also points out when the AI was the one at fault.

**Status: early version. Tried only in Claude chat. Not tried in Orca or other tools, including Claude Code.**

## Install

1. On this page, click **Code > Download ZIP** and unzip it.
2. Open the `skills` folder. The `prompt-habit-check` folder inside is the skill.

**Claude (web or desktop app)**

1. Compress the `prompt-habit-check` folder into its own ZIP.
2. Turn on **Settings > Capabilities > Code execution and file creation** (Free, Pro, Max).
3. Go to **Customize > Skills > + > Create skill > Upload a skill** and pick that ZIP.

**Claude Code (not tried yet)**

Copy the `prompt-habit-check` folder into `~/.claude/skills/`, then type `/prompt-habit-check`.

## Use

Say "check my prompting" (or "말버릇 진단"). The skill first asks which records to look at. It answers in your language, with at most three habits, each with a sentence you can reuse.

Listing your projects and reading other projects depends on the tools available where you run it. If it cannot reach your past chats, paste the conversation that went wrong.

## It adapts to you

Some people shout, some swear, some quietly say "start over". The skill learns your own way of showing frustration before picking moments.

## What it reads and sends

- Reads past chats or session records only when you call it, and only where you choose.
- Never copies or stores your conversations.
- Only if you say yes, it saves a short note (your frustration wording, up to three habits, counts, and your corrections) in your own Claude memory or a local file, so the next check can show what changed. Say "forget it" to remove it.
- Contains instructions only: no scripts, and no outside servers or services.
- The causes it names are the AI's opinion and can be wrong.

## Privacy

See the [Privacy](https://github.com/Mocaenic/prompt-habit-check/blob/main/PRIVACY.md) note.
