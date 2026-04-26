# Hook Flow

## Purpose
Documents the precise data transformation from raw agent hook payload to normalized HookEvent and through the policy evaluation path.

---

## Overview

```
Raw agent payload
  → Agent adapter (normalize to HookEvent)
    → Policy engine (rule evaluation)
      → Response to agent (allow / deny)
        → Async queue (event recording)
```

---

## Step 1: Payload Ingress

### Claude Code Path
Agent fires HTTP POST to `http://localhost:3101/v1/hooks/{event-type}`.

Raw payload example (PreToolUse):
```json
{
  "hook_event_name": "PreToolUse",
  "session_id": "abc123",
  "tool_name": "Write",
  "tool_input": { "file_path": "src/auth.ts", "content": "export const..." },
  "tool_use_id": "tool-uuid-456",
  "cwd": "/home/dev/myapp"
}
```

### Windsurf Path
Windsurf fires a shell command. The adapter script reads JSON on stdin, forwards it to the Hooks Bridge:

```bash
PAYLOAD=$(cat)
RESPONSE=$(echo "$PAYLOAD" | curl -s -X POST \
  "http://localhost:3101/v1/hooks/windsurf" \
  -H "Content-Type: application/json" \
  --data-binary @-)
```

Raw payload example (pre_write_code):
```json
{
  "agent_action_name": "pre_write_code",
  "trajectory_id": "traj-abc123",
  "execution_id": "exec-xyz789",
  "timestamp": "2026-04-16T10:00:00Z",
  "model_name": "Claude Sonnet 4",
  "tool_info": {
    "file_path": "src/auth.ts",
    "edits": [{ "old_string": "...", "new_string": "..." }]
  }
}
```

---

## Step 2: Zod Validation

Every payload is validated at ingress before any processing:

```typescript
const result = ClaudeCodePreToolUseSchema.safeParse(body);
if (!result.success) {
  logger.warn({ errors: result.error }, 'Invalid PreToolUse payload');
  return { decision: 'allow' };  // fail-open
}
```

Invalid payload → log + allow. Never block on parse failure.

---

## Step 3: Agent Adapter (Normalization)

One adapter function per agent normalizes the raw payload to `HookEvent`. This is the only place agent-specific code exists.

**Claude Code adapter:**
```typescript
function adaptClaudeCode(payload: ClaudeCodePayload): HookEvent {
  return {
    agentType: 'claude_code',
    eventPhase: phaseMap[payload.hook_event_name],
    sessionId: payload.session_id,
    turnId: payload.tool_use_id,
    toolName: payload.tool_name,            // already normalized
    filePath: payload.tool_input?.file_path,
    toolInput: payload.tool_input,
    cwd: payload.cwd,
  };
}
```

**Windsurf adapter:**
```typescript
function adaptWindsurf(payload: WindsurfPayload): HookEvent {
  return {
    agentType: 'windsurf',
    eventPhase: windsurfPhaseMap[payload.agent_action_name],
    sessionId: payload.trajectory_id,       // mapped from trajectory_id
    turnId: payload.execution_id,
    toolName: windsurfToolMap[payload.agent_action_name],  // e.g., 'Write'
    filePath: payload.tool_info?.file_path,
    toolInput: payload.tool_info,
    cwd: undefined,                         // Windsurf does not provide cwd
  };
}
```

After this point: all downstream code receives `HookEvent`. No agent-specific logic.

---

## Step 4: Policy Evaluation

Policy evaluation runs on `HookEvent` in memory. Rules are loaded from cache.

```typescript
async function evaluatePolicy(event: HookEvent, projectId: string): Promise<PolicyDecision> {
  const rules = await loadRules(projectId);  // cache → DB → []
  
  for (const rule of rules.sort((a, b) => a.priority - b.priority)) {
    if (matchesRule(event, rule)) {
      return {
        decision: rule.effect,   // 'allow' | 'deny'
        reason: rule.denyReason,
        ruleId: rule.id,
      };
    }
  }
  
  return { decision: 'allow' };  // default allow (no matching rule)
}

function matchesRule(event: HookEvent, rule: PolicyRule): boolean {
  if (rule.toolFilter && rule.toolFilter !== event.toolName) return false;
  if (rule.filePattern && !micromatch(event.filePath ?? '', rule.filePattern)) return false;
  // Additional condition checks...
  return true;
}
```

**Failure handling:**
```typescript
try {
  result = await evaluatePolicy(event, projectId);
} catch (err) {
  logger.error({ err }, 'Policy evaluation failed');
  result = { decision: 'allow' };  // fail-open, always
}
```

---

## Step 5: Response Formation

**Allow:**
```typescript
// Claude Code
return { hookSpecificOutput: { hookEventName: 'PreToolUse', permissionDecision: 'allow' } };

// Windsurf (exit code 0 from shell adapter)
process.exit(0);
```

**Deny:**
```typescript
// Claude Code
return {
  hookSpecificOutput: {
    hookEventName: 'PreToolUse',
    permissionDecision: 'deny',
    permissionDecisionReason: decision.reason,
  }
};

// Windsurf (exit code 2 from shell adapter)
console.error(decision.reason);  // stderr
process.exit(2);
```

The deny response is returned **immediately**. Logging happens async.

---

## Step 6: Async Event Recording

After responding to the agent (in parallel, not sequentially):

```typescript
// Fire and forget — never await in the hook handler
void queue.add('record-run-event', {
  runId,
  sessionId: event.sessionId,
  turnId: event.turnId,
  toolName: event.toolName,
  filePath: event.filePath,
  phase: event.eventPhase,
  decision: policyDecision.decision,
  ruleId: policyDecision.ruleId,
  timestamp: new Date().toISOString(),
});
```

Worker processes this job and inserts `run_event` with the idempotency key:
`{sessionId}-{turnId}-{phase}`

---

## Adding a New Agent

To support a new agent:
1. Create one new adapter function in `packages/hooks-bridge/src/adapters/[agent-name].ts`
2. Create one new endpoint or shell script for that agent's hook transport
3. Map the agent's event names to ContextOS phases
4. All downstream code is unchanged

---

## Do / Don't

**Do**
- Keep all agent-specific logic inside the adapter function. The adapter is the isolation boundary.
- Log the normalized `HookEvent` on every request (debug level) — it's the most useful debugging artifact.

**Don't**
- Await the queue.add() call inside the hook handler. Async recording must be fire-and-forget.
- Write `payload.hook_event_name` or `payload.agent_action_name` anywhere downstream of the adapter.