# Flowgamer Quest Validator

This repo is the `/quest-validate` skill for Claude Code. It validates Flowgamer quest completions by analyzing the user's workspace and submitting text-based proof.

## Install

```bash
git clone https://github.com/lucasgaravelli/flowgamer-quest.git .claude/skills/quest-validate --depth 1 && rm -rf .claude/skills/quest-validate/.git
```

## Token Setup

```bash
mkdir -p ~/.flowgamer && echo "fg_YOUR_TOKEN" > ~/.flowgamer/token
```

Get your token at: https://flowgamer.agentes-n8n.com.br/profile
