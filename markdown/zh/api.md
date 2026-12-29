# API 参考

引擎 HTTP 约定：鉴权、会话、工具调用与异步作业。

## 鉴权

设置 HYPER_ENGINE_API_KEY 后，除 /、/health、/docs、/docs/oauth2-redirect、/openapi.json 外均需 X-API-Key 或 Authorization: Bearer。缺失或错误密钥返回 401；空值关闭鉴权。用户身份可用 X-User-ID（默认 default）。

## 主要端点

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

## 工具调用约定

- 请求体为 {"arguments": {...}}；参数名与类型以 catalog inputSchema 为准。
- 计算失败通常返回 {"success": false, "error": "..."}；dispatch_compute 也会把异常收成该形状。
- requires_hypergraph 为真且会话无图时，调用被拦截并提示先加载数据。

## 异步作业

长耗时训练经 job_manager 提交后，工具响应含 async 与 job_id。客户端轮询 GET /sessions/{session_id}/jobs/{job_id} 直至终态；可用 after_seq 拉取进度增量。EngineClient（MCP 与 Agent）会自动 wait_job。进度写入 SQLite（WAL）。

> **MCP 作业超时**
> MCP 出站等待异步作业的默认超时为 HYPER_MCP_JOB_TIMEOUT=600 秒。

## 文档与健康

- GET /health：无需鉴权；返回服务名与会话计数等。
- GET /tools：返回完整工具目录（鉴权开启时需密钥）。
- GET /docs 与 /openapi.json：交互式文档与 OpenAPI；默认免鉴权。
