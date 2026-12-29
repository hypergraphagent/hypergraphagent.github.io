# Configuration

Common environment variables for the engine, agent, and MCP.

## Engine

| Variable | Default | Meaning |
| --- | --- | --- |
| HYPERAGENT_DATA_ROOT | ./data | Root of all persisted data |
| HYPER_ENGINE_HOST / PORT | 127.0.0.1 / 21121 | Engine HTTP listener |
| HYPER_ENGINE_API_KEY | empty | Enables API key auth when set |
| HYPER_ENGINE_URL | http://{host}:{port} | Engine address used by MCP and the agent |
| HYPER_STORAGE_BACKEND | file | file or memory |

## Agent

| Variable | Default | Meaning |
| --- | --- | --- |
| HYPER_LLM_BASE_URL / API_KEY / MODEL | — | OpenAI-compatible model gateway |
| HYPER_AGENT_TOOL_MODE | native | native (function calling) or text |
| HYPER_AGENT_MAX_STEPS | 8 | Maximum loop steps per question |
| HYPER_AGENT_USER_ID / SESSION_ID | agent / agent-default | Identity and session for one run |
| HYPER_AGENT_TEMPERATURE | 0.2 | Model temperature |
| HYPER_AGENT_REQUEST_TIMEOUT | 180 | Model request timeout in seconds |
| HYPER_AGENT_MEMORY_ROOT | {data}/agent_runtime/memory | Conversation memory on disk |

## MCP

| Variable | Default | Meaning |
| --- | --- | --- |
| HYPER_MCP_USER_ID / SESSION_ID | mcp / … | Identity used by MCP outbound calls |
| HYPER_MCP_JOB_TIMEOUT | 600 | Seconds to wait for async jobs over MCP |

## Configuration template

- pip / local quick start: run python -m hyper_engine init in your working directory to create a starter .env, then fill HYPER_LLM_* and engine variables from the tables above. The engine, demo, and Agent load .env from the current directory or its closest parent.
- From a source checkout: you can also copy .env.example at the repository root (and deploy/.env.example) into a local .env by hand.
- Do not commit a .env that contains secrets.
