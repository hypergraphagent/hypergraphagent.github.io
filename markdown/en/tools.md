# Hypergraph tools

25 tools in 9 groups; HTTP, MCP, and the agent share one catalog.

## Groups at a glance

| Group | Tools |
| --- | --- |
| data | load_hypergraph, clear_hypergraph, get_hypergraph_info |
| structure | compute_node_degrees, compute_hyperedge_cardinalities, find_s_connected_components, get_hyperedge_members, get_node_hyperedges, find_isolated_nodes |
| transform | to_clique_graph, to_star_graph |
| centrality | compute_centrality, compute_hypergraph_pagerank |
| community / path / similarity | detect_communities; shortest_path, average_shortest_path_length; hyperedge_similarity, node_similarity |
| dataset / ml | list_datasets, load_dataset, list_builtin_datasets; train_hypergraph_model, infer_hypergraph_model, list_models, delete_model |

> **Authoritative specs**
> Full descriptions and JSON Schemas live in hyper_engine/tool_catalog.py; also available at /docs and GET /tools when the engine is running.

## Execution layers

| Layer | Count | Notes |
| --- | --- | --- |
| compute | 16 | TOOL_METHODS in hyper_engine/compute.py; read the current hypergraph only |
| session | 4 | Handled by the service layer; may change the session graph (load / clear / load_dataset / list_datasets) |
| service | 5 | Need a user id or submit an async job (train / infer / model management / list_builtin_datasets) |

Parameters, defaults, and return shapes are in each catalog entry's inputSchema and description; GET /tools returns them.

## Three channels

- HTTP: POST /sessions/{sid}/tools/{name} with {"arguments": {...}}.
- MCP: python -m hyper_engine mcp (stdio) with dynamic registration of every tool.
- Agent: python -m agent_runtime ..., with the model selecting tools.

## Tool purpose summary

- data: load from hyperedge text / clear / size and density summary (get_hypergraph_info).
- structure: degree and cardinality distributions, components sharing at least s hyperedges, membership queries, isolated nodes.
- centrality: several scores on the clique-expanded graph, or native hypergraph PageRank over node–hyperedge walks.
- community / path / similarity: Louvain and related community detection; shortest paths; Jaccard on member sets or incident-hyperedge sets.
- dataset / ml: list and load datasets; async train, infer, list and delete model artifacts.

## Example tool notes

### Load dataset · load_dataset

Load a built-in or registered dataset into the current session by dataset_id.

- `dataset_id` (string, required): Dataset id, e.g. hypergraph-small
- `scope` (string): Lookup scope

Returns: Load status and a size summary of the hypergraph.


### Train hypergraph model · train_hypergraph_model

Train an HGNN-family model on the session hypergraph; long runs return as async jobs.

- `model_type` (string): hgnn / hgcn / hnhn / unignn

Returns: A job id, or metrics and model artifact info when finished.

