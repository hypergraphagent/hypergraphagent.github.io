# Agent runtime

Orchestrate tool calls with an OpenAI-compatible model gateway; native and text protocols are supported.

## Loop and protocols

agent_runtime reads HYPER_LLM_* and HYPER_ENGINE_URL. Within a max-step loop it sends system prompts, memory, and the user question to the model; tool calls go through tool_bridge → EngineClient and results are fed back; otherwise it returns the final answer.

- native: model function calling.
- text: textual tool protocol when function calling is unavailable (--mode text or HYPER_AGENT_TOOL_MODE=text), with <tool_call> / <answer>.

## Memory

ConversationMemory keeps the conversation window for one run and may persist under HYPER_AGENT_MEMORY_ROOT. There is no long-term user profile or skills subsystem. In interactive mode, :reset clears memory and :quit exits.

## How to run

Prefer python -m hyper_engine init to create a .env in the current directory, then set HYPER_LLM_* (and HYPER_ENGINE_* as needed). The engine, demo, and Agent load that .env automatically—manual export is usually unnecessary.

```bash
# After .env is configured and the engine is running:
python -m agent_runtime "Load hypergraph-small and describe its communities"
python -m agent_runtime
python -m agent_runtime --mode text "…"
```

> **Optional: temporary export**
> Without a .env, you can temporarily set HYPER_LLM_BASE_URL, HYPER_LLM_API_KEY, HYPER_LLM_MODEL, and HYPER_ENGINE_URL=http://127.0.0.1:21121 in the current shell. See Quickstart for the full pip path.

## Related environment variables

| Variable | Default | Meaning |
| --- | --- | --- |
| HYPER_AGENT_TOOL_MODE | native | native or text |
| HYPER_AGENT_MAX_STEPS | 8 | Max loop steps per question |
| HYPER_AGENT_USER_ID / SESSION_ID | agent / agent-default | Identity and session shared by one run |
| HYPER_AGENT_TEMPERATURE | 0.2 | Model temperature |
| HYPER_AGENT_REQUEST_TIMEOUT | 180 | Model request timeout in seconds |
