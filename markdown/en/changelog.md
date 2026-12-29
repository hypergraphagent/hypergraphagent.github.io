# Documentation changelog

Version notes for this documentation site.

## 2026-12-29

- Docs site is now hosted on GitHub Pages: https://hypergraphagent.github.io

## 2026-12-28

- Quickstart now follows the MultiOS pip path: venv, hyper_engine init / automatic .env loading, one-terminal background engine, and packaged hyper_engine demo—including Windows PowerShell.
- Agent runtime and Configuration pages now prefer .env via init; export is documented as optional.
- Docs site published on Cloudflare Workers: https://hyperagent-docs.hyperagentdocs.workers.dev

## 2026-12-23 (thicken)

- Thickened existing pages with field tables, execution layers, ADR summaries, training defaults, troubleshooting, more endpoints, and deployment detail—sourced only from repository docs/.
- Added reference pages: configuration (engine/agent/MCP env vars) and extending (ADD_A_TOOL four steps + HGNN operator).
- Overview start-here cards now link configuration and extending; architecture describes agent_runtime and mcp_service each reaching the engine via HTTP/EngineClient.

## 2026-12-23

- Initial focused documentation site (EN/ZH covers and core pages): overview, quickstart, architecture, agent-runtime, hyper-engine, tools, hypergraph-ml, api, deployment.
- Aligned with repository v0.1.0: local-first, 25 tools; agent_runtime and mcp_service reach the engine over HTTP.
