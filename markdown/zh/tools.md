# 超图工具

25 个工具、9 个分组；HTTP、MCP 与 Agent 共用同一目录。

## 分组一览

| 分组 | 工具 |
| --- | --- |
| data | load_hypergraph, clear_hypergraph, get_hypergraph_info |
| structure | compute_node_degrees, compute_hyperedge_cardinalities, find_s_connected_components, get_hyperedge_members, get_node_hyperedges, find_isolated_nodes |
| transform | to_clique_graph, to_star_graph |
| centrality | compute_centrality, compute_hypergraph_pagerank |
| community / path / similarity | detect_communities; shortest_path, average_shortest_path_length; hyperedge_similarity, node_similarity |
| dataset / ml | list_datasets, load_dataset, list_builtin_datasets; train_hypergraph_model, infer_hypergraph_model, list_models, delete_model |

> **权威规格**
> 完整 description 与 JSON Schema 以仓库 hyper_engine/tool_catalog.py 为准；引擎启动后也可在 /docs 与 GET /tools 查看。

## 执行分层

| 层 | 数量 | 说明 |
| --- | --- | --- |
| compute | 16 | hyper_engine/compute.py 的 TOOL_METHODS；只读当前超图 |
| session | 4 | service 层处理；会改写会话超图（如 load / clear / load_dataset / list_datasets） |
| service | 5 | 需要 user id 或提交异步作业（训练 / 推理 / 模型管理 / list_builtin_datasets） |

参数、默认值与返回形状见每条 catalog 的 inputSchema 与 description；GET /tools 原样返回。

## 三条通道

- HTTP：POST /sessions/{sid}/tools/{name}，body 为 {"arguments": {...}}。
- MCP：python -m hyper_engine mcp（stdio），动态注册全部工具。
- Agent：python -m agent_runtime ...，由模型选择工具。

## 工具用途摘要

- data：从超边文本加载 / 清空 / 规模与密度摘要（get_hypergraph_info）。
- structure：度与基数分布、至少共享 s 条超边的连通分量、成员查询、孤立节点。
- centrality：团展开图上的多种中心性，或节点–超边随机游走的超图 PageRank。
- community / path / similarity：Louvain 等社群检测；最短路与平均最短路；成员集 / 关联超边集的 Jaccard。
- dataset / ml：列出与加载数据集；异步训练、推理、列出与删除模型工件。

## 示例工具说明

### 加载数据集 · load_dataset

按 dataset_id 加载内置或已注册数据集到当前会话。

- `dataset_id` (string, 必填): 数据集标识，例如 hypergraph-small
- `scope` (string): 查找范围

返回：加载状态与超图规模摘要。


### 训练超图模型 · train_hypergraph_model

在当前会话超图上训练 HGNN 家族模型；长任务以异步作业返回。

- `model_type` (string): hgnn / hgcn / hnhn / unignn

返回：作业 id 或完成后的指标与模型工件信息。

