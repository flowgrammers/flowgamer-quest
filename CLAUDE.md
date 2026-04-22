# Flowgamer Quest Validator

This repo contains the `/quest-validate` skill for Claude Code.

## What it does

Validates Flowgamer quest completions directly from the terminal. Claude analyzes your workspace, checks if quest criteria are met, and submits text-based proof to the Flowgamer API.

## Setup

### 1. Install the skill

Copy the skill folder into your project's `.claude/skills/` directory:

```bash
# From your project root
mkdir -p .claude/skills
cp -r path/to/flowgamer-quest/.claude/skills/quest-validate .claude/skills/
```

Or clone this repo and symlink:

```bash
git clone https://github.com/lucasgaravelli/flowgamer-quest.git ~/.flowgamer-quest
ln -s ~/.flowgamer-quest/.claude/skills/quest-validate .claude/skills/quest-validate
```

### 2. Get your CLI token

1. Create an account at [flowgamer.agentes-n8n.com.br](https://flowgamer.agentes-n8n.com.br)
2. Go to your **Profile** page
3. Click **Generate CLI Token**
4. Copy the `fg_...` token (shown only once)

### 3. Set the token

```bash
export FLOWGAMER_TOKEN=fg_your_token_here
```

To persist, add to your shell profile (`~/.bashrc`, `~/.zshrc`, etc.).

## Usage

Inside Claude Code, run:

```
/quest-validate <quest_id>
```

Claude will:
1. Fetch the quest instructions from the API
2. Analyze your workspace files and configurations
3. Generate an evidence report
4. Submit the proof if all criteria pass
5. Show you XP awarded

## API Reference

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/cli/quests/{id}` | GET | Fetch quest details |
| `/api/cli/quests` | GET | List all quests with status |
| `/api/cli/submit` | POST | Submit quest proof |
| `/api/cli/progress` | GET | Get user progress |

All endpoints require `Authorization: Bearer <FLOWGAMER_TOKEN>` header.

## Requirements

- [Claude Code](https://claude.ai/code) installed
- A Flowgamer account with CLI token
- The `FLOWGAMER_TOKEN` environment variable set
