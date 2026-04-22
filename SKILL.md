---
name: quest-validate
description: Validates quest completion by analyzing workspace files, output, and configurations. Submits text-based proof to Flowgamer API — zero storage cost.
---

# Quest Validate

Validate a Flowgamer quest by analyzing the user's workspace and submitting textual proof.

## Usage

```
/quest-validate <quest_id>
```

If no quest_id is provided, fetch the user's next available quest automatically.

## API Base URL

```
https://flowgamer.agentes-n8n.com.br
```

## Step 1: Load CLI Token

The token can be in two places (check in order):

1. **Environment variable**: `$FLOWGAMER_TOKEN`
2. **Config file**: `~/.flowgamer/token`

```bash
# Try env var first
TOKEN="$FLOWGAMER_TOKEN"

# If empty, try config file
if [ -z "$TOKEN" ]; then
  TOKEN=$(cat ~/.flowgamer/token 2>/dev/null)
fi
```

**If no token is found anywhere**, stop and show this message:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  FLOWGAMER — Token nao encontrado
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Para validar quests, voce precisa de um token CLI.

1. Acesse: https://flowgamer.agentes-n8n.com.br/profile
2. Clique em "Gerar Token CLI"
3. Copie o token (comeca com fg_...)
4. Execute no terminal:

   mkdir -p ~/.flowgamer && echo "fg_SEU_TOKEN" > ~/.flowgamer/token

Depois rode /quest-validate novamente.
```

Then stop execution. Do not proceed without a valid token.

## Step 2: Determine which quest to validate

**If quest_id was provided as argument:** Use it directly.

**If no quest_id was provided:** Fetch the user's next quest:

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://flowgamer.agentes-n8n.com.br/api/cli/progress"
```

The response contains a `next_quest` object. Use its `id` field. If `next_quest` is null, all quests are complete — congratulate the user and stop.

## Step 3: Fetch quest details

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://flowgamer.agentes-n8n.com.br/api/cli/quests/QUEST_ID"
```

**If response contains `"completed": true`:** Tell the user this quest is already completed and show their progress. Suggest running without an ID to get the next quest.

Parse the response to get:
- `quest.title` — Quest name
- `quest.instructions` — Full instructions with criteria
- `quest.xp_reward` — XP to be earned
- `quest.difficulty` — 1-5 stars

Display:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  QUEST: {title}
  Dificuldade: {"★" * difficulty} | XP: {xp_reward}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

{instructions}

Analisando workspace...
```

## Step 4: Analyze workspace

Read the quest `instructions` carefully. Extract every criterion that needs to be verified.

For each criterion, check the user's workspace:

- **File existence**: Use Glob/Read to check if required files exist
- **File content**: Read files and verify they contain required patterns, configurations, or structures
- **Command output**: Run safe read-only commands (e.g., `git log --oneline -5`, `ls`, `cat`) to verify state
- **Configuration**: Check `.claude/settings.json`, `CLAUDE.md`, `package.json`, etc.

**IMPORTANT RULES:**
- NEVER create, modify, or delete any file in the user's workspace
- NEVER fake or fabricate evidence — only report what actually exists
- NEVER run destructive commands
- Be thorough — check ALL criteria mentioned in the instructions
- Include actual file snippets and command output as evidence

Build a structured evidence report:

```
=== Quest Validation Report ===
Quest: {title} ({quest_id})
Date: {YYYY-MM-DD HH:MM UTC}
Workspace: {current working directory}

--- Criteria Check ---
[PASS] Criterion 1: {description of what was found}
[PASS] Criterion 2: {description of what was found}
[FAIL] Criterion 3: {expected X but found Y}

--- Files Analyzed ---
- path/to/file1.ts (exists, 120 lines, contains required pattern)
- path/to/file2.md (exists, has ## headers at 3 levels)

--- Evidence ---
File: path/to/file1.ts (lines 10-25)
```
{actual code snippet}
```

Command: git log --oneline -3
```
{actual output}
```

--- Result ---
PASSED: X/Y criteria met
```

## Step 5: Submit or report failure

### If ALL criteria pass:

Submit the evidence via API:

```bash
curl -s -X POST \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"quest_id":"QUEST_ID","proof_type":"text","proof_text":"EVIDENCE_REPORT"}' \
  "https://flowgamer.agentes-n8n.com.br/api/cli/submit"
```

**IMPORTANT**: The `proof_text` field must be a JSON-escaped string. Escape all quotes, newlines, and special characters properly.

On success, display:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  QUEST COMPLETA! ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  {title}
  +{xp_awarded} XP | Total: {new_total_xp} XP

  Para a proxima quest, rode:
  /quest-validate
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### If any criterion fails:

Do NOT submit. Instead show:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  QUEST NAO VALIDADA ✗
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  {title}

  Criterios faltando:
  - {criterion 1}: {what's missing and how to fix}
  - {criterion 2}: {what's missing and how to fix}

  Corrija e rode /quest-validate {quest_id} novamente.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Error Handling

- **401 Unauthorized**: Token is invalid or expired. Tell user to generate a new one at /profile.
- **404 Not Found**: Quest ID doesn't exist. Show available quests hint.
- **Network error**: API might be down. Tell user to try again in a few minutes.
- **Empty response**: Treat as error, show raw response for debugging.

Always wrap API calls with error checking. Never proceed on a failed API call.
