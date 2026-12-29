# 文档更新记录

本技术文档站的版本记录。

## 2026-12-29

- 文档站改由 GitHub Pages 托管：https://hypergraphagent.github.io

## 2026-12-28

- Quickstart 改为 MultiOS pip 流程：venv、hyper_engine init / .env 自动加载、单终端后台启动引擎、包内 hyper_engine demo；含 Windows PowerShell。
- Agent runtime 与 Configuration 页改为优先 .env（init），export 仅作可选说明。
- 文档站发布到 Cloudflare Workers：https://hyperagent-docs.hyperagentdocs.workers.dev

## 2026-12-23（加厚）

- 加厚既有章节：字段表、执行分层、ADR 摘要、训练默认值、排查、更多端点与部署细节；内容仅取自仓库 docs/。
- 新增 reference 页：configuration（引擎/Agent/MCP 环境变量）、extending（ADD_A_TOOL 四步 + HGNN 算子）。
- overview「从这里开始」卡片补链 configuration 与 extending；架构页说明 agent_runtime 与 mcp_service 均经 HTTP/EngineClient 访问引擎。

## 2026-12-23

- 首发精简技术文档站（中英封面与核心章节）：overview、quickstart、architecture、agent-runtime、hyper-engine、tools、hypergraph-ml、api、deployment。
- 对齐仓库 v0.1.0：本地优先、25 工具；agent_runtime 与 mcp_service 经 HTTP 访问引擎。
