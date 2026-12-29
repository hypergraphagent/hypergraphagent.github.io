# Agent 运行时

用 OpenAI 兼容模型网关编排工具调用，支持 native 与 text 两种协议。

## 循环与协议

agent_runtime 读取 HYPER_LLM_* 与 HYPER_ENGINE_URL，在最大步数内：把系统提示、记忆与用户问题交给模型；若返回工具调用，则经 tool_bridge → EngineClient 执行并回灌；否则输出最终答案。

- native：模型 function calling。
- text：无 function calling 时用文本协议（--mode text 或 HYPER_AGENT_TOOL_MODE=text），含 <tool_call> / <answer>。

## 记忆

ConversationMemory 保存同一次运行的对话窗口，可选落盘到 HYPER_AGENT_MEMORY_ROOT。不提供长期用户画像或技能子系统。交互模式下 :reset 清空记忆，:quit 退出。

## 启动方式

推荐先用 python -m hyper_engine init 生成当前目录的 .env，并填写 HYPER_LLM_*（以及按需的 HYPER_ENGINE_*）。引擎、demo 与 Agent 会自动读取该 .env，一般不必再手动 export。

```bash
# After .env is configured and the engine is running:
python -m agent_runtime "Load hypergraph-small and describe its communities"
python -m agent_runtime
python -m agent_runtime --mode text "…"
```

> **可选：临时 export**
> 没有 .env 时，也可在当前 shell 临时设置：export HYPER_LLM_BASE_URL=…、HYPER_LLM_API_KEY=…、HYPER_LLM_MODEL=…、HYPER_ENGINE_URL=http://127.0.0.1:21121。完整 pip 快速开始见 Quickstart。

## 相关环境变量

| 变量 | 默认 | 含义 |
| --- | --- | --- |
| HYPER_AGENT_TOOL_MODE | native | native 或 text |
| HYPER_AGENT_MAX_STEPS | 8 | 每问最大循环步数 |
| HYPER_AGENT_USER_ID / SESSION_ID | agent / agent-default | 单次运行共享的身份与会话 |
| HYPER_AGENT_TEMPERATURE | 0.2 | 模型温度 |
| HYPER_AGENT_REQUEST_TIMEOUT | 180 | 模型请求超时（秒） |
