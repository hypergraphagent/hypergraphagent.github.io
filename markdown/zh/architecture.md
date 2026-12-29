# 架构说明

agent_runtime 与 mcp_service 各自经 HTTP/EngineClient 访问超图引擎；工具目录为单一真相源。

## 分层

hyper_engine 提供数据、算法、HGNN 与 FastAPI。mcp_service 把工具目录动态注册为 MCP 工具（stdio），经 EngineClient 转发到引擎 HTTP。agent_runtime 编排 OpenAI 兼容模型与工具桥，同样经 EngineClient 调用引擎 HTTP。

```text
agent_runtime  ──HTTP/EngineClient──▶  hyper_engine (+ hyper_ml)
mcp_service     ──HTTP/EngineClient──▶  hyper_engine
   (Agent CLI)       (MCP stdio)           (data + algorithms + ML)
```

## 工具目录 SSOT

hyper_engine/tool_catalog.py 声明全部 25 个工具的 name / description / inputSchema / category。HTTP 分发、MCP 注册与 Agent 工具声明都从这里读取，避免多副本漂移。tool_execution.py 补充 writes_session / requires_hypergraph；validate_catalog() 校验目录与 compute.TOOL_METHODS 一致。

## 一次请求路径

```text
Agent.run(query)
  → gateway.complete(messages, tools)
  → tool_call → ToolBridge → EngineClient
  → POST /sessions/{sid}/tools/{name}
  → catalog dispatch (session / service / compute)
  → async jobs polled to a terminal state
  → result fed back → final answer
```

以 train_hypergraph_model 为例：服务层经 job_manager 提交作业并返回 {async, job_id}；EngineClient 自动 wait_job 轮询至终态，再把指标回灌给模型。

## 设计边界

- 无独立前端与 BFF；本站是技术文档，不是产品工作台。
- 默认文件存储；记忆为会话窗口级 ConversationMemory。
- 模型网关为非流式 OpenAI 兼容 complete。
- 无外部图数据库 / 无 Docker 强依赖；MCP 依赖 httpx + mcp，Agent 再加 openai。

## ADR 摘要

| ADR | 决策 | 代价 |
| --- | --- | --- |
| 0001 关联矩阵 | COO 关联矩阵 H 为唯一内存表示；容器只读，编辑生成新对象 | 无边方向、无类型边；更丰富关系需副作用数组建模 |
| 0002 工具目录 SSOT | HTTP / MCP / Agent 共用 tool_catalog.py | 规格与实现两处须同名；校验在测试时捕捉不一致 |
| 0003 本地优先 | 无 BFF、无前端；三包 + 文件/内存存储 | 无账户 / 项目 / 配额 / 浏览器 UI |

## 关键文件索引

| 关注点 | 位置 |
| --- | --- |
| 超图数据容器 / 序列化 | hyper_engine/hypergraph_data.py, io.py, codec.py |
| 结构层与计算分发 | hypergraph_structure.py, compute.py |
| 工具目录与服务 | tool_catalog.py, service.py, app.py |
| HGNN | hyper_ml/operators.py, model.py, trainer.py, infer.py |
| MCP / Agent | mcp_service/bridge.py, client.py; agent_runtime/agent.py, tool_bridge.py |
