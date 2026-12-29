# 超图引擎

关联矩阵数据模型、经典算法、会话与异步作业、FastAPI 服务。

## 数据模型

HyperGraphData 是唯一内存表示：COO 关联矩阵加可选数组。引擎、算法与 HGNN 都读该对象。超边可含任意数量节点，成员关系存为形状 [num_nodes, num_hyperedges] 的关联矩阵 H：hyperedge_index[0] 为节点 id，[1] 为超边 id，shape 为 [2, nnz]。hyperedge_ptr 为可选的每超边 CSR 偏移；缺省时由 hyperedge_index 推导。对象只读，编辑会构造新 HyperGraphData，保证快照一致。

## 字段一览

| 字段 | 形状 / 类型 | 含义 |
| --- | --- | --- |
| num_nodes / num_hyperedges | int | 规模 |
| hyperedge_weight | [M] float | 超边权重 |
| node_feat / hyperedge_feat | [N, *] / [M, *] float | 特征 |
| node_text / hyperedge_text | list[str] | 名称或文本 |
| node_label / hyperedge_label | [N] 或 [N, C] | 标签 |
| train_mask / val_mask / test_mask | [N] bool | 节点划分掩码 |
| id2node / id2hedge | {int: str} | 名称映射 |

## 序列化

按扩展名选择格式：.json 使用 hypergraph_data.v1，其他扩展名为 NPZ。v1 要求 hyperedge_index；schema 名须为 hypergraph_data.v1（可省略）。保存写入 schema、num_nodes、num_hyperedges、name、hyperedge_index 及已有可选字段。NPZ 用同名字段存数组，元数据以下划线前缀（_schema、_num_nodes、_metadata_json 等）。

## 经典算法

- 结构：节点度、超边基数、s-连通分量、孤立节点、超边/节点邻接查询。
- 变换：团展开（边权为共享超边权重之和）、星展开（节点–超边二分图）。
- 中心性 / 社群 / 路径 / 相似度：团展开图上的度/介数/接近/特征向量/PageRank；超图原生 PageRank；Jaccard。

## 会话与作业

每个会话持有当前超图快照。长耗时训练经 job_manager 异步执行，状态与进度写入 SQLite（WAL + 游标分页）；上层轮询作业并用 after_seq 拉取进度增量直到终态。
