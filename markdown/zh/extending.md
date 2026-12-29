# 扩展工具与算子

新增纯计算工具的四步流程，以及注册新的 HGNN 算子。

## 新增工具概览

工具规格集中在 hyper_engine/tool_catalog.py。新增纯计算工具通常改三处，再校验。HTTP、MCP 与 Agent 会自动看到新工具。

## 1. 在 compute.py 实现

```python
def my_tool(hg: HyperGraphData, args: dict) -> dict:
    ...
    return {"success": True, ...}

TOOL_METHODS = {
    ...
    "my_tool": HyperCompute.my_tool,
}
```

方法只读当前超图，不得改会话状态或写盘。失败返回 {"success": False, "error": "..."}；dispatch_compute 也会把异常收成同形，但明确错误信息对模型更有用。

## 2. 在 tool_catalog.py 追加规格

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

description 是模型所见内容：写清参数、默认与返回形状。category 用于分组；现有分组为 data、structure、transform、centrality、community、path、similarity、dataset、ml。

## 3. 在 tool_execution.py 声明资源

```python
"my_tool": {"writes_session": False, "requires_hypergraph": True},
```

requires_hypergraph 在会话无图时拦截调用；writes_session 标记会改会话状态的工具。缺省条目会回退到保守屏障，可运行但可能阻塞并发。

## 4. 校验

```bash
python -c "from hyper_engine.tool_execution import validate_catalog; print(validate_catalog())"
```

空列表表示目录与 TOOL_METHODS 一致。重启引擎后 GET /tools 列出新工具，调用走 POST /sessions/{sid}/tools/my_tool。MCP 注册与 Agent 工具列表随之更新。

## 会话层与服务层工具

- 会话层（load_hypergraph、clear_hypergraph、load_dataset、list_datasets）由服务层处理，不在 TOOL_METHODS 中。
- 服务层（train_hypergraph_model、infer_hypergraph_model、list_models、delete_model、list_builtin_datasets）需要 user id 或异步作业。
- 两套定义在 tool_execution.py；实现时跟随 service.py 中对应分支。

## 新增 HGNN 算子

在 hyper_ml/operators.py 增加分支，并把名称注册进 MODELS。之后 train_hypergraph_model 即可把该名称作为 model 参数接受。

- [现有模型与训练默认值](https://hypergraphagent.github.io/zh/hypergraph-ml/)
- [工具目录与执行分层](https://hypergraphagent.github.io/zh/tools/)
