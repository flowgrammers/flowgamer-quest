# Flowgamer Quest Validator

> Validate [Flowgamer](https://flowgamer.agentes-n8n.com.br) quests directly from your terminal using Claude Code.

## What is Flowgamer?

Flowgamer is a gamification platform for Claude Code. Complete quests, earn XP, and climb the leaderboard — learning validated by execution, not theory.

## Quick Start

### 1. Install

```bash
# Clone into your home directory
git clone https://github.com/lucasgaravelli/flowgamer-quest.git ~/.flowgamer-quest

# Link the skill into your project
mkdir -p .claude/skills
ln -s ~/.flowgamer-quest/.claude/skills/quest-validate .claude/skills/quest-validate
```

### 2. Configure

Get your token at [flowgamer.agentes-n8n.com.br/profile](https://flowgamer.agentes-n8n.com.br/profile) and set it:

```bash
export FLOWGAMER_TOKEN=fg_your_token_here
```

### 3. Use

```
/quest-validate <quest_id>
```

## How it works

```
You run /quest-validate abc123
        │
        ▼
Claude fetches quest instructions from API
        │
        ▼
Claude analyzes your workspace
(files, configs, command output)
        │
        ▼
Generates evidence report
        │
        ▼
Submits proof → You earn XP!
```

## License

MIT
