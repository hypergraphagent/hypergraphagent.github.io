# HypergraphAgent documentation

HypergraphAgent is a local-first hypergraph data agent: it represents hypergraphs as incidence matrices, gathers evidence with classic algorithms and HGNN models, and orchestrates analysis over HTTP, MCP, or an agent runtime.

## What is HypergraphAgent

HypergraphAgent wraps hypergraph data, structure algorithms, and hypergraph neural networks (HGNN / HyperGCN / HNHN / UniGNN) as one engine toolset. Load an incidence-matrix hypergraph or a built-in dataset, then call tools in natural language or over HTTP/MCP for structure analysis, training, and inference.

The product boundary is a local-first backend: file storage by default, one process to run the core path, no separate frontend or BFF, and no hard dependency on an external graph database. agent_runtime and mcp_service each call hyper_engine over HTTP via EngineClient.

## Start here

- [Quickstart](https://hypergraphagent.github.io/en/quickstart/): Install with pip, create .env, start the engine in one terminal, and run the demo or Agent (including Windows).
- [Architecture](https://hypergraphagent.github.io/en/architecture/): Access paths, tool-catalog SSOT, and a request path.
- [Hypergraph tools](https://hypergraphagent.github.io/en/tools/): 25 tools in 9 groups shared by HTTP, MCP, and the agent.
- [Hypergraph learning](https://hypergraphagent.github.io/en/hypergraph-ml/): HGNN family, built-in datasets, training and inference jobs.
- [API reference](https://hypergraphagent.github.io/en/api/): Sessions, tool calls, async jobs, and auth conventions.
- [Configuration](https://hypergraphagent.github.io/en/configuration/): Common engine, agent, and MCP environment variables.
- [Extending](https://hypergraphagent.github.io/en/extending/): Four steps to add a compute tool, plus registering an HGNN operator.
- [Deployment](https://hypergraphagent.github.io/en/deployment/): API keys, reverse proxies, Docker Compose, and systemd.

## Scope and boundaries

- Good fit: natural-language or API-driven hypergraph analysis/training/inference; plugging hypergraph tools into MCP clients; a local or intranet explainable compute service.
- Not a fit today: general property-graph / knowledge-graph platforms; multi-tenant production user systems; distributed training frameworks.

## Three packages

| Package | Role |
| --- | --- |
| hyper_engine (+ hyper_ml) | Data, classic algorithms, HGNN, FastAPI, sessions, and async jobs |
| mcp_service | stdio MCP: dynamically registers the catalog and forwards via EngineClient |
| agent_runtime | OpenAI-compatible model orchestration and tool bridge, also via EngineClient |

> **Access paths**
> agent_runtime and mcp_service each reach hyper_engine through EngineClient.

## Key design decisions

- Incidence COO: arbitrary hyperedge size; degrees, s-connectivity, and HGNN all operate on one H (ADR 0001).
- Tool-catalog SSOT: name / description / inputSchema / category for 25 tools written once (ADR 0002).
- Local-first with no BFF or frontend: one process and file storage cover the core path (ADR 0003).

- [Architecture and ADR summaries](https://hypergraphagent.github.io/en/architecture/)
- [Environment variable reference](https://hypergraphagent.github.io/en/configuration/)
