# 超图学习

纯 numpy/scipy 实现的 HGNN 家族，以及三个内置带标签数据集。

## 模型

| 标识 | 传播方式 |
| --- | --- |
| hgnn | 对称归一化谱卷积：Dv^-1/2 H W De^-1 H^T Dv^-1/2 |
| hgcn | 随机游走式归一化：Dv^-1 H W De^-1 H^T |
| hnhn | 两阶段节点–超边传播，阶段间非线性 |
| unignn | 团展开后 GCN 式传播（A = H W H^T，加自环） |

名称注册在 hyper_ml/operators.py 的 MODELS 中。不需要深度学习框架。

## 内置数据集

数据集为可控生成的社区超图（非原始 Cora/Citeseer 下载），定义于 hyper_ml/datasets.py，带节点标签与 20%/20%/60% 划分。名称保留类数与特征规模以便对照。

| dataset_id | 规模 | 特征 / 每类超边 / seed |
| --- | --- | --- |
| hypergraph-small | 3×20 = 60 节点 | 16 / 8 / 42 |
| hypergraph-cora-mini | 5×40 = 200 节点 | 32 / 12 / 1 |
| hypergraph-citeseer-mini | 6×40 = 240 节点 | 48 / 10 / 7 |

## 训练与推理

train_hypergraph_model 以异步作业训练节点分类模型：返回 async=true 与 job_id，客户端轮询至终态。当前超图必须有 node_label；node_feat 与 train/val/test 掩码可选。infer_hypergraph_model 按 model_id 加载工件并返回预测；有标签时附带 accuracy 与 macro-F1。

| 参数 | 默认 |
| --- | --- |
| hidden | 16 |
| layers | 2 |
| dropout | 0.5 |
| lr | 0.05 |
| epochs | 200 |
| weight_decay | 0.0005 |
| patience | 60 |
| seed | 42 |
| save | true |

## 实现模块

- hyper_ml/model.py：前向、损失、梯度与 Adam。
- hyper_ml/trainer.py / infer.py：训练与推理入口。
- hyper_ml/metrics.py：accuracy、macro-F1、混淆矩阵与分类报告。
- hyper_ml/artifact_store.py：已保存模型工件。
