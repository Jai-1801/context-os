# Integration Map

## Purpose
Documents every external integration ContextOS connects to: how it authenticates, what it reads/writes, and how failures are handled.

---

## Integrations Overview

| Integration | Mode | Auth | Direction | Failure Mode |
|---|---|---|---|---|
| Claude Code hooks | Both | None (local) | Claude Code → Hooks Bridge | Fail-open always |
| Windsurf Cascade hooks | Both | None (local) | Windsurf → Hooks Bridge (via shell) | Exit 0 (allow) on error |
| Claude Code MCP | Both | None (local) | Claude Code ↔ MCP Server (stdio) | Return error to agent |
| Windsurf MCP | Both | None (local) | Windsurf → MCP Server (:3100) | Return empty |
| Ollama | Both | None | NL Assembly → localhost:11434 | Skip enrichment (Tier 2 result) |
| Anthropic API | Both | API key | NL Assembly → Anthropic | Fall back to Gemini → Ollama |
| Gemini API | Both | API key | NL Assembly → Google | Fall back to Ollama |
| Graphify CLI | Both | None | ContextOS CLI subprocess | Error displayed, pack unchanged |
| Jira (Atlassian) | Team | OAuth 2.0 3LO | Web App → Jira REST API v3 | Show error, skip Jira data |
| GitHub | Team | GitHub App | Web App → GitHub API | Show error, skip GitHub data |
| Clerk | Team | JWT | All cloud routes | 401 on invalid token |
| Supabase Postgres | Team | Connection string | Cloud services → Supabase | Circuit breaker → fail-open |
| Upstash Redis | Team | REST URL | Cloud services → Upstash | Circuit breaker → fail-open |

---

## Agent Integrations

### Claude Code

**Hook transport:** HTTP POST  
**Endpoint:** `POST http://localhost:3101/v1/hooks/{event-type}`  
**Config:** `.mcp.json` in project root (MCP) + Claude Code settings (hooks)

**Hook payload:**
```json
{
  "hook_event_name": "PreToolUse",
  "session_id": "abc123",
  "tool_name": "Write",
  "tool_input": { "file_path": "src/auth.ts", "content": "..." },
  "tool_use_id": "tool-uuid-456",
  "cwd": "/home/dev/myapp"
}
```

**Block response:**
```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "Payments module requires context pack"
  }
}
```

**MCP config:**
```json
{ "mcpServers": { "contextos": { "type": "stdio", "command": "node", "args": ["~/.contextos/bin/mcp-server.js"] } } }
```

---

### Windsurf Cascade

**Hook transport:** Shell command (not HTTP). ContextOS provides an adapter script.  
**Adapter:** `~/.windsurf/hooks/contextos.sh` (reads JSON on stdin, POSTs to :3101)

**Windsurf event mapping:**

| Windsurf Event | ContextOS Event | Blockable? |
|---|---|---|
| `pre_write_code` | `pre_tool_use` (Write/Edit) | Yes — exit code 2 |
| `pre_run_command` | `pre_tool_use` (Bash) | Yes — exit code 2 |
| `pre_mcp_tool_use` | `pre_tool_use` (MCP:*) | Yes — exit code 2 |
| `post_write_code` | `post_tool_use` | No |
| `post_run_command` | `post_tool_use` | No |
| `post_cascade_response` | `session_end` proxy | No |

Block signal: exit code 2 (specified in Windsurf docs). Exit code 0 = allow.

**MCP config:**
```json
{ "mcpServers": { "contextos": { "serverUrl": "http://localhost:3100" } } }
```

---

## LLM Integrations

### Provider Selection (NL Assembly)

Priority order:
1. `ANTHROPIC_API_KEY` set → Claude (claude-3-5-haiku-20241022)
2. `GEMINI_API_KEY` set → Gemini (gemini-1.5-flash)
3. Ollama running at localhost:11434 with llama3.1:8b → Ollama
4. None → `enrichment_status = "skipped"` (valid operating state, not an error)

All providers return the same structured output (JSON schema enforced):
```json
{
  "summary": "...",
  "breaking_changes": [...],
  "key_decisions": [...],
  "risk_level": "low | medium | high"
}
```

---

## Graphify CLI

**Type:** External CLI (not built by ContextOS)  
**Invocation:** `contextos graphify analyze ./my-project` → ContextOS spawns Graphify as subprocess

**Output consumed:** `graph.json`
```json
{
  "nodes": [{ "id": "...", "type": "function|class|file", "label": "...", "degree": 12 }],
  "edges": [{ "source": "...", "target": "...", "type": "depends_on" }],
  "communities": [{ "id": "...", "label": "auth-module", "nodeIds": [...] }]
}
```

**Failure handling:** If Graphify is not installed, ContextOS prompts to install. If Graphify fails, error is displayed in CLI; no data is modified in ContextOS.

---

## Jira (Atlassian)

**Auth:** OAuth 2.0 3LO (three-legged OAuth)  
**API:** REST API v3  
**Content format:** ADF (Atlassian Document Format) for rich text fields  
**Webhooks:** HMAC-verified payloads (ContextOS verifies `X-Hub-Signature`)

**What ContextOS reads:**
- Issue details (type, summary, status, assignee)
- Project metadata

**What ContextOS writes:**
- Currently: none (read-only integration in v2)

**Failure mode:** Jira API unavailable → show warning in dashboard, continue with local data only.

---

## GitHub Governance

**Auth:** GitHub App (not OAuth user tokens)  
**API:** GitHub REST API v3 + GraphQL v4 (for repository graph)

**What ContextOS reads:**
- `CODEOWNERS` file → maps file paths to owning teams
- Branch protection rulesets → read and display active rules
- Repository structure → builds repository graph index for policy enrichment

**What ContextOS writes:**
- Currently: none (read-only integration in v2)

**Features:**
- CODEOWNERS parsing: on import or webhook trigger, parse CODEOWNERS and map entries to ContextOS policy enrichment data
- Branch protection display: show current branch protection rules in the dashboard settings view

**Failure mode:** GitHub API unavailable → show warning, policy evaluation falls back to non-GitHub-enriched rules.

---

## Clerk (Auth — Team Mode)

**Type:** Third-party auth service  
**Auth model:** JWT tokens issued by Clerk, verified in cloud API middleware

**What ContextOS uses:**
- JWT verification (public key from Clerk)
- `org_id` claim for org-scoped data access
- `sub` claim for user identity

**Local hook secret alternative:** For adapter shell scripts (which can't hold user JWTs), a `LOCAL_HOOK_SECRET` is generated on `contextos team login` and maps to the org without requiring a user JWT.

---

## Do / Don't

**Do**
- Treat all external integrations as optional. Every integration has a defined failure mode that allows the system to continue.
- Verify Jira webhook HMAC signatures. Never skip this.
- Store Anthropic/Gemini API keys as environment variables only — never in DB or config files.

**Don't**
- Block agent hooks while waiting for Jira or GitHub API responses. Integrations are enrichment, not gatekeepers.
- Expose the `LOCAL_HOOK_SECRET` in logs, error messages, or over any unencrypted channel.
- Mix GitHub App credentials with user OAuth tokens — they serve different purposes.