# API reference

Engine HTTP conventions: auth, sessions, tool calls, and async jobs.

## Authentication

When HYPER_ENGINE_API_KEY is set, every route except /, /health, /docs, /docs/oauth2-redirect, and /openapi.json requires X-API-Key or Authorization: Bearer. A missing or wrong key returns 401; an empty value disables authentication. Identity may be sent as X-User-ID (default default).

## Main endpoints

**GET** `/health`

**GET** `/tools`

**POST** `/sessions/{session_id}`

**POST** `/sessions/{session_id}/tools/{tool_name}`

**GET** `/sessions/{session_id}/jobs/{job_id}`

```bash
curl -X POST http://127.0.0.1:21121/sessions/s1/tools/compute_node_degrees \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <token>" \
  -d '{"arguments": {"top_k": 5}}'
```

## Tool-call contract

- Request body is {"arguments": {...}}; names and types follow each catalog inputSchema.
- Compute failures usually return {"success": false, "error": "..."}; dispatch_compute also shapes exceptions that way.
- When requires_hypergraph is true and the session has no graph, the call is blocked until data is loaded.

## Async jobs

After job_manager submits a long training run, the tool response includes async and job_id. Clients poll GET /sessions/{session_id}/jobs/{job_id} until a terminal state; after_seq fetches progress increments. EngineClient (used by MCP and the agent) wait_job automatically. Progress is stored in SQLite (WAL).

> **MCP job timeout**
> MCP outbound waits for async jobs default to HYPER_MCP_JOB_TIMEOUT=600 seconds.

## Docs and health

- GET /health: no auth; returns service name and session count among other fields.
- GET /tools: returns the full tool catalog (API key required when auth is on).
- GET /docs and /openapi.json: interactive docs and OpenAPI; exempt from auth by default.
