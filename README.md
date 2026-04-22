# Flowgamer Quest Validator

> Validate [Flowgamer](https://flowgamer.agentes-n8n.com.br) quests directly from your terminal using Claude Code.

## What is Flowgamer?

Flowgamer is a gamification platform for Claude Code. Complete quests, earn XP, and climb the leaderboard — learning validated by execution, not theory.

## Install (1 command)

Run this inside any project where you use Claude Code:

```bash
git clone https://github.com/lucasgaravelli/flowgamer-quest.git .claude/skills/quest-validate --depth 1 && rm -rf .claude/skills/quest-validate/.git
```

That's it. The skill is now available as `/quest-validate` in Claude Code.

> **Tip:** You can also add this to your global skills at `~/.claude/skills/quest-validate` to have it available in every project.

## Setup (first time only)

1. Create your account at [flowgamer.agentes-n8n.com.br](https://flowgamer.agentes-n8n.com.br)
2. Go to **Profile** and click **Generate CLI Token**
3. Save the token:

```bash
mkdir -p ~/.flowgamer && echo "fg_YOUR_TOKEN" > ~/.flowgamer/token
```

## Usage

Inside Claude Code, type:

```
/quest-validate
```

Claude will automatically fetch your next quest, analyze your workspace, and submit proof if all criteria pass.

You can also validate a specific quest:

```
/quest-validate <quest_id>
```

## How it works

```
/quest-validate
      |
      v
Load token from ~/.flowgamer/token
      |
      v
Fetch quest instructions from API
      |
      v
Analyze your workspace
(read files, check configs, run safe commands)
      |
      v
Generate evidence report
      |
      v
All criteria pass? --> Submit proof --> +XP!
      |
      v (fail)
Show what's missing and how to fix it
```

## Uninstall

```bash
rm -rf .claude/skills/quest-validate
```

## License

MIT
