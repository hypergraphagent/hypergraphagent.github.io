# Hypergraph learning

HGNN-family models in pure numpy/scipy, plus three built-in labeled datasets.

## Models

| Id | Propagation |
| --- | --- |
| hgnn | Symmetric normalized spectral convolution: Dv^-1/2 H W De^-1 H^T Dv^-1/2 |
| hgcn | Random-walk style normalization: Dv^-1 H W De^-1 H^T |
| hnhn | Two-stage node–hyperedge propagation with a nonlinearity between stages |
| unignn | GCN-style propagation after clique expansion (A = H W H^T, self-loops added) |

Names are registered in MODELS in hyper_ml/operators.py. No deep-learning framework is required.

## Built-in datasets

Datasets are controlled community hypergraphs (not downloaded Cora/Citeseer), defined in hyper_ml/datasets.py, with node labels and a 20%/20%/60% split. Names keep class counts and feature sizes for reference.

| dataset_id | Size | Features / hedges per class / seed |
| --- | --- | --- |
| hypergraph-small | 3×20 = 60 nodes | 16 / 8 / 42 |
| hypergraph-cora-mini | 5×40 = 200 nodes | 32 / 12 / 1 |
| hypergraph-citeseer-mini | 6×40 = 240 nodes | 48 / 10 / 7 |

## Training and inference

train_hypergraph_model trains a node-classification model as an async job: it returns async=true and a job_id; the client polls to a terminal state. The hypergraph must have node_label; node_feat and train/val/test masks are optional. infer_hypergraph_model loads an artifact by model_id and returns predictions; with labels it also reports accuracy and macro-F1.

| Parameter | Default |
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

## Implementation modules

- hyper_ml/model.py: forward pass, loss, gradients, and Adam.
- hyper_ml/trainer.py / infer.py: training and inference entry points.
- hyper_ml/metrics.py: accuracy, macro-F1, confusion matrix, and classification report.
- hyper_ml/artifact_store.py: saved model artifacts.
