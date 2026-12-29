# Hyper Engine

Incidence-matrix data model, classic algorithms, sessions and async jobs, FastAPI service.

## Data model

HyperGraphData is the only in-memory representation: a COO incidence matrix plus optional arrays. The engine, algorithms, and HGNN all read this object. A hyperedge may hold any number of nodes; memberships are H of shape [num_nodes, num_hyperedges]: hyperedge_index[0] = node id, [1] = hyperedge id, shape [2, nnz]. hyperedge_ptr is an optional CSR-style offset per hyperedge; without it offsets are derived from hyperedge_index. The object is read-only; edits build a new HyperGraphData so algorithms see one consistent snapshot.

## Field reference

| Field | Shape / type | Meaning |
| --- | --- | --- |
| num_nodes / num_hyperedges | int | Size |
| hyperedge_weight | [M] float | Hyperedge weights |
| node_feat / hyperedge_feat | [N, *] / [M, *] float | Features |
| node_text / hyperedge_text | list[str] | Names or text |
| node_label / hyperedge_label | [N] or [N, C] | Labels |
| train_mask / val_mask / test_mask | [N] bool | Node split masks |
| id2node / id2hedge | {int: str} | Name maps |

## Serialization

Format follows the file extension: .json uses hypergraph_data.v1; any other extension is NPZ. v1 requires hyperedge_index; schema must equal hypergraph_data.v1 (may be omitted). Saves write schema, num_nodes, num_hyperedges, name, hyperedge_index, and every present optional field. NPZ stores arrays under the same field names, with metadata prefixed by an underscore (_schema, _num_nodes, _metadata_json, …).

## Classic algorithms

- Structure: node degree, hyperedge cardinality, s-connected components, isolated nodes, membership queries.
- Transforms: clique expansion (edge weight = sum of shared hyperedge weights) and star expansion (node–hyperedge bipartite graph).
- Centrality / community / path / similarity: degree/betweenness/closeness/eigenvector/PageRank on the clique-expanded graph; native hypergraph PageRank; Jaccard.

## Sessions and jobs

Each session holds the current hypergraph snapshot. Long-running training runs asynchronously via job_manager with status/progress in SQLite (WAL + cursor pagination); callers poll jobs and fetch progress increments with after_seq until a terminal state.
