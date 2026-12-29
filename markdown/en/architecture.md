# Architecture

agent_runtime and mcp_service each access the hypergraph engine over HTTP/EngineClient; the tool catalog is the single source of truth.

## Layers

hyper_engine owns data, algorithms, HGNN, and FastAPI. mcp_service dynamically registers the catalog as MCP tools (stdio) and forwards calls over EngineClient to engine HTTP. agent_runtime orchestrates an OpenAI-compatible model and a tool bridge, and also calls the engine over HTTP via EngineClient.

```text
agent_runtime  ──HTTP/EngineClient──▶  hyper_engine (+ hyper_ml)
mcp_service     ──HTTP/EngineClient──▶  hyper_engine
   (Agent CLI)       (MCP stdio)           (data + algorithms + ML)
```

## Tool-catalog SSOT

hyper_engine/tool_catalog.py declares all 25 tools (name / description / inputSchema / category). HTTP dispatch, MCP registration, and agent tool declarations all read from it to avoid drift. tool_execution.py adds writes_session / requires_hypergraph; validate_catalog() checks the catalog against compute.TOOL_METHODS.

## Request path

```text
Agent.run(query)
  → gateway.complete(messages, tools)
  → tool_call → ToolBridge → EngineClient
  → POST /sessions/{sid}/tools/{name}
  → catalog dispatch (session / service / compute)
  → async jobs polled to a terminal state
  → result fed back → final answer
```

For train_hypergraph_model, the service layer submits via job_manager and returns {async, job_id}; EngineClient wait_job polls to a terminal state, then metrics are fed back to the model.

## Design boundaries

- No separate frontend or BFF; this site is documentation, not a product workspace.
- File storage by default; memory is session-scoped ConversationMemory.
- The model gateway is a non-streaming OpenAI-compatible complete call.
- No external graph DB / no hard Docker dependency; MCP needs httpx + mcp, the agent adds openai.

## ADR summaries

| ADR | Decision | Trade-off |
| --- | --- | --- |
| 0001 Incidence matrix | COO incidence matrix H is the sole in-memory form; the container is read-only | No edge direction or typed edges; richer relations use side arrays |
| 0002 Tool-catalog SSOT | HTTP / MCP / Agent share tool_catalog.py | Spec and implementation must agree on names; validation catches mismatches at test time |
| 0003 Local-first | No BFF or frontend; three packages + file/memory storage | No accounts, projects, quotas, or browser UI |

## Key file index

| Concern | Location |
| --- | --- |
| Hypergraph container / I/O | hyper_engine/hypergraph_data.py, io.py, codec.py |
| Structure layer and compute dispatch | hypergraph_structure.py, compute.py |
| Catalog and service | tool_catalog.py, service.py, app.py |
| HGNN | hyper_ml/operators.py, model.py, trainer.py, infer.py |
| MCP / Agent | mcp_service/bridge.py, client.py; agent_runtime/agent.py, tool_bridge.py |
