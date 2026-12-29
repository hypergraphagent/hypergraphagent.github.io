# Extending tools and operators

Four steps to add a pure-compute tool, plus registering a new HGNN operator.

## Adding a tool

Tool specs live in hyper_engine/tool_catalog.py. Adding a pure-compute tool usually takes three edits, then validation. HTTP, MCP, and the agent pick up the new tool automatically.

## 1. Implement in compute.py

```python
def my_tool(hg: HyperGraphData, args: dict) -> dict:
    ...
    return {"success": True, ...}

TOOL_METHODS = {
    ...
    "my_tool": HyperCompute.my_tool,
}
```

The method reads the current hypergraph and must not change session state or write to disk. Report failures as {"success": False, "error": "..."}; dispatch_compute turns exceptions into the same shape, but a specific message is more useful to the model.

## 2. Add a spec in tool_catalog.py

```python
{
    "name": "my_tool",
    "description": "What it does.\n\nParameters:\n- foo (optional, default 10): ...\n\nReturns: ...",
    "inputSchema": {
        "type": "object",
        "properties": {"foo": {"type": "integer", "default": 10}},
        "required": [],
    },
    "category": "structure",
}
```

description is what the model sees: include parameters, defaults, and the return shape. category groups the tool; existing groups are data, structure, transform, centrality, community, path, similarity, dataset, and ml.

## 3. Declare resources in tool_execution.py

```python
"my_tool": {"writes_session": False, "requires_hypergraph": True},
```

requires_hypergraph blocks the call when the session has no graph; writes_session marks tools that modify session state. A tool without an entry falls back to a conservative barrier, which works but may block concurrent execution.

## 4. Verify

```bash
python -c "from hyper_engine.tool_execution import validate_catalog; print(validate_catalog())"
```

An empty list means the catalog and TOOL_METHODS agree. After restarting the engine, GET /tools lists the new tool and calls go to POST /sessions/{sid}/tools/my_tool. MCP registration and the agent's tool list follow automatically.

## Session- and service-layer tools

- Session-layer tools (load_hypergraph, clear_hypergraph, load_dataset, list_datasets) are handled by the service layer and are not in TOOL_METHODS.
- Service-layer tools (train_hypergraph_model, infer_hypergraph_model, list_models, delete_model, list_builtin_datasets) need a user id or an async job.
- Both sets are defined in tool_execution.py; follow the matching branch in service.py.

## Adding an HGNN operator

Add a branch in hyper_ml/operators.py and register the name in MODELS. train_hypergraph_model then accepts it as the model argument.

- [Existing models and training defaults](https://hypergraphagent.github.io/en/hypergraph-ml/)
- [Tool catalog and execution layers](https://hypergraphagent.github.io/en/tools/)
