# 配置与环境变量

引擎、Agent 与 MCP 的常用环境变量。

## 引擎

| 变量 | 默认 | 含义 |
| --- | --- | --- |
| HYPERAGENT_DATA_ROOT | ./data | 全部持久化数据根目录 |
| HYPER_ENGINE_HOST / PORT | 127.0.0.1 / 21121 | 引擎 HTTP 监听 |
| HYPER_ENGINE_API_KEY | 空 | 非空则启用 API Key 鉴权 |
| HYPER_ENGINE_URL | http://{host}:{port} | MCP 与 Agent 使用的引擎地址 |
| HYPER_STORAGE_BACKEND | file | file 或 memory |

## Agent

| 变量 | 默认 | 含义 |
| --- | --- | --- |
| HYPER_LLM_BASE_URL / API_KEY / MODEL | — | OpenAI 兼容模型网关 |
| HYPER_AGENT_TOOL_MODE | native | native（function calling）或 text |
| HYPER_AGENT_MAX_STEPS | 8 | 每问最大循环步数 |
| HYPER_AGENT_USER_ID / SESSION_ID | agent / agent-default | 单次运行身份与会话 |
| HYPER_AGENT_TEMPERATURE | 0.2 | 模型温度 |
| HYPER_AGENT_REQUEST_TIMEOUT | 180 | 模型请求超时（秒） |
| HYPER_AGENT_MEMORY_ROOT | {data}/agent_runtime/memory | 对话记忆落盘目录 |

## MCP

| 变量 | 默认 | 含义 |
| --- | --- | --- |
| HYPER_MCP_USER_ID / SESSION_ID | mcp / … | MCP 出站调用使用的身份 |
| HYPER_MCP_JOB_TIMEOUT | 600 | 等待异步作业的秒数 |

## 配置模板

- pip / 本机快速开始：在工作目录执行 python -m hyper_engine init，生成起始 .env，再按上表填写 HYPER_LLM_* 与引擎相关变量。引擎、demo 与 Agent 会自动读取当前目录或最近上级目录中的 .env。
- 源码开发：也可对照仓库根目录的 .env.example（以及 deploy/.env.example）手工复制为 .env。
- 不要把含密钥的 .env 提交到 Git。
