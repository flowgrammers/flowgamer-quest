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

## How it works

1. **Fetch quest instructions** from the Flowgamer API
2. **Analyze the workspace** — read files, check configurations, inspect output
3. **Generate evidence** — structured text describing what was found and whether criteria are met
4. **Submit proof** via `POST /api/cli/submit` with `proof_type: 'text'`

## Steps

### Step 1: Load CLI token

Read the user's CLI token. The token should be available in their environment or stored locally.

```bash
# Check for token in environment
echo $FLOWGAMER_TOKEN
```

If no token is found, instruct the user to:
1. Go to their profile at `flowgamer.agentes-n8n.com.br/profile`
2. Generate a CLI token
3. Set it: `export FLOWGAMER_TOKEN=fg_...`

### Step 2: Fetch quest details

```bash
curl -s -H "Authorization: Bearer $FLOWGAMER_TOKEN" \
  "https://flowgamer.agentes-n8n.com.br/api/cli/quests/{{quest_id}}"
```

Parse the response to get:
- `title`: Quest name
- `instructions`: What needs to be done
- `xp_reward`: Points awarded

### Step 3: Analyze workspace

Based on the quest instructions, analyze the user's workspace:

- **File existence**: Check if required files exist (e.g., `CLAUDE.md`, `.claude/skills/`, hooks)
- **File content**: Verify files contain required patterns or configurations
- **Command output**: Run commands to verify setup (e.g., `git log`, `npm test`)
- **Configuration**: Check `.claude/settings.json`, `package.json`, etc.

Build a structured evidence report:

```
=== Quest Validation Report ===
Quest: {title}
Date: {timestamp}

--- Criteria Check ---
[PASS] Criterion 1: Description of what was found
[PASS] Criterion 2: Description of what was found
[FAIL] Criterion 3: Expected X but found Y

--- Files Analyzed ---
- path/to/file1.ts (exists, contains required pattern)
- path/to/file2.md (exists, 45 lines)

--- Evidence ---
{relevant code snippets or command output}

--- Result ---
{PASSED | FAILED}: X/Y criteria met
```

### Step 4: Submit proof

If validation passes, submit the evidence:

```bash
curl -s -X POST \
  -H "Authorization: Bearer $FLOWGAMER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "quest_id": "{{quest_id}}",
    "proof_type": "text",
    "proof_text": "{{evidence_report}}"
  }' \
  "https://flowgamer.agentes-n8n.com.br/api/cli/submit"
```

### Step 5: Report result

Show the user:
- Whether the quest was validated
- XP awarded
- New total XP
- Which criteria passed/failed

## Important Notes

- **Never fake evidence** — only report what actually exists in the workspace
- **Be thorough** — check all criteria mentioned in the quest instructions
- **Include snippets** — show relevant code/config excerpts as proof
- If validation fails, explain what's missing and how to fix it
- The evidence text is stored in the database and visible on the web UI
