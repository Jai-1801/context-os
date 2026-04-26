# Mode Behavior

## Purpose
Documents exactly what changes between Solo Mode and Team Mode, and how the storage adapter pattern makes those changes transparent to business logic.

---

## Principles
- Mode is a storage adapter, not a code fork.
- `if (mode === 'solo')` never appears in business logic.
- Both modes run the same service code. Only the adapter returned by `createDb()` differs.
- Local services in both modes always write to local SQLite — team mode adds cloud sync, not cloud-primary writes.

---

## Mode Detection

Each service reads `CONTEXTOS_MODE` from:
1. Environment variable: `CONTEXTOS_MODE=team`
2. Config file: `~/.contextos/config.json` → `{ "mode": "team" }`
3. Default: `solo`

`createStorageAdapter(mode)` is called once at service startup and returns the appropriate adapter. All services receive this adapter via dependency injection.

---

## What Changes Per Mode

| Concern | Solo Mode | Team Mode |
|---|---|---|
| **Database (local)** | SQLite WAL (`~/.contextos/data.db`) | SQLite WAL (same) |
| **Database (cloud)** | Not applicable | Postgres (Supabase) — cloud-deployed services only |
| **Vector search** | sqlite-vec KNN (brute-force) | pgvector HNSW (Postgres) |
| **Worker queue** | SQLite `pending_jobs` table, in-process | BullMQ + Upstash Redis |
| **Cache** | In-process `Map<string, {value, expiresAt}>` | Upstash Redis (key-value) |
| **Auth** | None — all requests accepted | Clerk JWT (three-mode middleware) |
| **Sync** | Not applicable | Sync Daemon: local → cloud batch every 30s |
| **Policy rule source** | Local SQLite | Local SQLite (read cache) + cloud pull every 60s |
| **Feature pack source** | Local SQLite | Local SQLite (read cache) + cloud pull every 60s |
| **Cloud services** | Not applicable | Web App (cloud-deployed), BullMQ workers, cloud API |
| **Rate limiting** | None | Redis sliding window per org (Lua script) |
| **Circuit breakers** | None needed | cockatiel per external dependency (Redis, DB, Anthropic, Ollama) |
| **Dead-letter queue** | `status = 'failed'` in pending_jobs | Named BullMQ DLQ (`${name}-dead`), visible in dashboard |

---

## What Does NOT Change Per Mode

- All business logic (policy evaluation, context pack assembly, hook normalization)
- All service code (Hooks Bridge, MCP Server, Web App, Semantic Diff, NL Assembly)
- Local SQLite as the write destination for local services
- The `HookEvent` normalized type
- The three-tier pack assembly flow
- Fail-open guarantee on all error paths
- Response-first, record-second principle

---

## Storage Adapter Interface

```typescript
interface StorageAdapter {
  db(): Db;           // Drizzle instance (better-sqlite3 | postgres-js)
  queue(): IQueue;    // SQLiteQueue | BullMQQueue
  cache(): ICache;    // InProcessCache | RedisCache
}

// Factory
function createStorageAdapter(mode: 'solo' | 'team'): StorageAdapter {
  if (mode === 'team') return new CloudStorageAdapter();
  return new LocalStorageAdapter();
}
```

Services receive `StorageAdapter` via their constructor. They call `adapter.db()`, `adapter.queue()`, `adapter.cache()` — never `new Database()` or `new Redis()` directly.

---

## Solo Mode: In-Process Worker Queue

The solo worker runs inside the Hooks Bridge process. It polls every 500ms:

```sql
SELECT * FROM pending_jobs
WHERE status = 'pending' AND run_after <= datetime('now')
ORDER BY created_at ASC
LIMIT 10
```

Processor functions are identical to their BullMQ counterparts — only the dispatch mechanism differs.

Retry: 3 attempts, backoff: 1s → 5s → 30s. After 3 failures: `status = 'failed'`.

---

## Team Mode: Auth Middleware (Three Modes)

All cloud API routes use a three-mode auth middleware:

```typescript
async function authMiddleware(req, next) {
  const auth = req.headers.get('Authorization')?.slice(7);
  
  // Mode 1: Dev bypass (solo or local dev)
  if (auth === 'sk_test_replace_me') {
    req.orgId = 'org_dev_local';
    req.userId = 'user_dev_local';
    return next();
  }
  
  // Mode 2: Local hook secret (agent adapter scripts calling cloud)
  if (isLocalHookSecret(auth)) {
    req.orgId = orgFromSecret(auth);
    return next();
  }
  
  // Mode 3: Clerk JWT (production)
  const payload = await verifyClerk(auth);
  req.orgId = payload.org_id;
  req.userId = payload.sub;
  return next();
}
```

The `LOCAL_HOOK_SECRET` is generated on `contextos team login` and stored in `~/.contextos/config.json` (`chmod 600`). It allows local adapter shell scripts to authenticate against cloud APIs without embedding user tokens.

---

## Mode Upgrade Path: Solo → Team

When a developer activates team mode:

1. Run `contextos team login` — authenticates with Clerk, stores JWT + local hook secret
2. Sync Daemon starts: begins pushing all `synced_at IS NULL` records to cloud
3. Feature packs and policy rules pull from cloud (cloud is single writer for these in team mode)
4. sqlite-vec embeddings: re-embed from stored text into pgvector on first team sync

> **Do not attempt to transfer sqlite-vec float32 blobs directly to pgvector.** Re-embedding from the original text is the safe path. The source text is always persisted alongside the embedding.

---

## Do / Don't

**Do**
- Always read `CONTEXTOS_MODE` once at startup and pass the adapter via DI. Never read the env var in handler code.
- Test business logic against both adapters in CI (`CONTEXTOS_MODE=solo` and `CONTEXTOS_MODE=team` with a test Postgres).

**Don't**
- Write `if (mode === 'solo')` anywhere outside `createStorageAdapter()`.
- Use Redis directly in service code — always go through `adapter.cache()`.
- Assume team mode means cloud-primary writes. Local services always write locally first.