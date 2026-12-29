# HypergraphAgent 技术文档

HypergraphAgent 是本地优先的超图数据智能体：用关联矩阵表示超图，通过经典算法与 HGNN 获取证据，经 HTTP / MCP / Agent 编排分析与解释。

## 认识 HypergraphAgent

HypergraphAgent 把超图数据、结构算法与超图神经网络（HGNN / HyperGCN / HNHN / UniGNN）封装为一套引擎工具。你可以加载关联矩阵超图或内置数据集，用自然语言或 HTTP/MCP 调用工具，完成结构分析、训练与推理。

产品边界是本地优先后端：默认文件存储、单进程可跑通，无独立前端与 BFF，无外部图数据库强依赖。agent_runtime 与 mcp_service 各自经 HTTP（EngineClient）调用 hyper_engine。

## 从这里开始

- [快速开始](https://hypergraphagent.github.io/zh/quickstart/): 用 pip 安装、生成 .env，单终端后台启动引擎并跑通 demo / Agent（含 Windows）。
- [架构说明](https://hypergraphagent.github.io/zh/architecture/): 访问路径、工具目录 SSOT 与一次请求路径。
- [超图工具](https://hypergraphagent.github.io/zh/tools/): 25 个工具、9 个分组，HTTP / MCP / Agent 共用。
- [超图学习](https://hypergraphagent.github.io/zh/hypergraph-ml/): HGNN 家族、内置数据集、训练与推理作业。
- [API 参考](https://hypergraphagent.github.io/zh/api/): 会话、工具调用、异步作业与鉴权约定。
- [配置与环境变量](https://hypergraphagent.github.io/zh/configuration/): 引擎 / Agent / MCP 常用环境变量。
- [扩展工具与算子](https://hypergraphagent.github.io/zh/extending/): 新增纯计算工具的四步流程，以及注册 HGNN 算子。
- [部署](https://hypergraphagent.github.io/zh/deployment/): API Key、反向代理、Docker Compose 与 systemd。

## 范围与边界

- 适合：自然语言或 API 驱动的超图分析 / 训练 / 推理；给 MCP 客户端接入超图工具；本机或内网可解释计算服务。
- 不适合（当前）：通用属性图 / 知识图谱平台；多租户生产级用户体系；分布式训练框架。

## 三层包结构

| 包 | 职责 |
| --- | --- |
| hyper_engine (+ hyper_ml) | 数据、经典算法、HGNN、FastAPI、会话与异步作业 |
| mcp_service | stdio MCP：动态注册工具目录，经 EngineClient 转发 |
| agent_runtime | OpenAI 兼容模型编排与工具桥，同样经 EngineClient |

> **访问路径**
> agent_runtime 与 mcp_service 各自经 EngineClient 访问 hyper_engine。

## 关键设计决策

- 关联矩阵 COO：超边任意基数；度、s-连通与 HGNN 都作用在同一 H 上（见 ADR 0001）。
- 工具目录 SSOT：25 个工具的 name / description / inputSchema / category 只写一次（见 ADR 0002）。
- 本地优先无 BFF / 前端：单进程文件存储即可跑通核心路径（见 ADR 0003）。

- [架构与 ADR 摘要](https://hypergraphagent.github.io/zh/architecture/)
- [环境变量一览](https://hypergraphagent.github.io/zh/configuration/)
