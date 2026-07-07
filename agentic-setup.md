# Agentic Setup

## Architecture

```
                 ┌───────────────┐
                 │  Coordinator  │
                 └───────┬───────┘
            ┌────────────┼────────────┐
            ▼             ▼             ▼
        Triage        Research       Drafting
```

Each sub-agent runs in its own isolated context, returns structured
JSON to the coordinator (not free-form text).

Triage agent: Classifies incoming customer support tickets by category and urgency, and routes them.

Research agent: Gathers all context needed to resolve a ticket, once it's been triaged.

Drafting agent: Writes the final customer-facing reply, using triage + research output.

---

## Config files

```
your-project/
├── CLAUDE.md                          ← project root, NOT inside .claude/
├── .mcp.json                          ← project root, NOT inside .claude/
│
└── .claude/
    ├── settings.json                  ← shared, committed to git
    ├── settings.local.json            ← personal overrides, gitignored
    │
    └── agents/
        ├── triage-agent.md
        ├── research-agent.md
        └── drafting-agent.md
```

**Rule:** `settings.json` = global deny wall (applies to all agents).
Each agent's `allowed-tools` = what that agent specifically may use,
within what settings.json permits.

---

## Example: `.claude/agents/research-agent.md`

```yaml
---
name: research-agent
allowed-tools: Read, mcp__postgres, mcp__internal-crm
model: claude-sonnet-5
---
Read-only. Gather account/ticket context, return JSON with sources.
```

## Example: `settings.json` 

```json
{
  "permissions": {
    "deny": ["mcp__internal-crm(write)", "mcp__postgres(write)", "Bash(rm -rf *)"],
    "allow": ["mcp__postgres(read-only queries)", "mcp__internal-crm(read)"]
  }
}
```

---

## Example: `mcp.json`
```json
"_comment": "This is PROJECT-level and SHARED by all sub-agents (triage, research, drafting). Each sub-agent's own .md file (allowed-tools) decides which of these servers it's actually permitted to call.",
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://localhost/support_db"
      ],
      "env": {}
    }
```

---

## Flow

```
Ticket → Triage (classify) → Research (context) → Drafting (reply) → Human review → Sent
```
