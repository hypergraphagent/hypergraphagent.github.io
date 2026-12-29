# 快速开始

用 pip 安装 HypergraphAgent（无需源码），单终端后台启动引擎，并通过 .env 跑通演示或 Agent。

## 说明

这份快速开始直接用 pip 安装，不需要下载源码。Linux / macOS / WSL 共用 Bash/Zsh 流程；Windows 原生使用 PowerShell。引擎在后台运行，当前目录的 .env 会被引擎、demo 与 Agent 自动读取，无需每个窗口再 export / 设置 $env:。

> **版本说明**
> hyper_engine init 与内置 hyper_engine demo 自包含这些命令的包版本起可用。若 pip install --upgrade HypergraphAgent 后仍无法识别，说明新版本尚未发布到 PyPI。

## 环境要求

- Python 3.10+（开发常用 3.11）
- Linux / macOS / WSL，或 Windows 原生（PowerShell）
- Docker 可选；核心链路不需要

## Linux / macOS / WSL：安装与配置

```bash
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install --upgrade HypergraphAgent

# Create a starter .env in the current directory
.venv/bin/python -m hyper_engine init
```

用编辑器打开生成的 .env，设置模型网关：

```dotenv
HYPER_LLM_BASE_URL=https://your-model-provider.example/v1
HYPER_LLM_API_KEY=your-api-key
HYPER_LLM_MODEL=your-model-name
```

- HYPER_LLM_BASE_URL 是 Agent 必需的；本地网关无需鉴权时 HYPER_LLM_API_KEY 可留空。
- 默认 native 模式请选用支持 function calling 的模型，否则使用 --mode text。
- 快速开始请保留本地默认：HYPER_ENGINE_HOST=127.0.0.1、HYPER_ENGINE_PORT=21121、HYPER_ENGINE_API_KEY 留空。
- .env 从当前目录或最近上级目录读取，会跨终端保留；不要提交到 Git。

> **源码开发**
> 从仓库开发请在根目录执行 pip install -e ".[dev]"。可选：pip install "HypergraphAgent[torch]"。HGNN 算子用 numpy/scipy，不依赖 torch。详见本地开发指南。

## Linux / macOS / WSL：启动、演示与 Agent

在同一个终端执行：

```bash
# Start the engine in the background
.venv/bin/python -m hyper_engine api >engine.log 2>&1 &
ENGINE_PID=$!

# Wait up to ~15 seconds for the engine to become healthy
for i in {1..30}; do
  if curl -fsS http://127.0.0.1:21121/health >/dev/null; then break; fi
  sleep 0.5
done
curl -fsS http://127.0.0.1:21121/health

# End-to-end demo (no LLM required; shipped inside the package)
.venv/bin/python -m hyper_engine demo

# Agent (reads the model settings from .env)
.venv/bin/python -m agent_runtime "Load hypergraph-small and describe its communities"

```

- 末尾的 & 让引擎后台运行，ENGINE_PID 保存进程号；健康检查失败时查看 engine.log。
- 交互式 Agent：.venv/bin/python -m agent_runtime；:reset 清空记忆，:quit 退出。
- .env 会自动加载，新开终端无需再 export。

引擎运行时可打开 http://127.0.0.1:21121/docs。结束后停止后台引擎：

```bash
kill "$ENGINE_PID"
```

## Windows（PowerShell）：安装与配置

在准备保存 .env 与演示数据的目录中打开一个 PowerShell 窗口：

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install --upgrade HypergraphAgent

# Create a starter .env in the current directory
.\.venv\Scripts\python.exe -m hyper_engine init
notepad .env
```

在 .env 中设置模型网关（字段含义与 Unix 流程相同）：

```dotenv
HYPER_LLM_BASE_URL=https://your-model-provider.example/v1
HYPER_LLM_API_KEY=your-api-key
HYPER_LLM_MODEL=your-model-name
```

## Windows（PowerShell）：启动、演示与 Agent

```powershell
# Start the engine as a hidden background process
$python = (Resolve-Path ".\.venv\Scripts\python.exe").Path
$engine = Start-Process -FilePath $python -ArgumentList "-m", "hyper_engine", "api" -PassThru -WindowStyle Hidden -RedirectStandardOutput "engine.log" -RedirectStandardError "engine.err"

# Wait up to ~20 seconds for the engine to become healthy
$health = $null
for ($i = 0; $i -lt 40; $i++) {
    try {
        $health = Invoke-RestMethod -Uri "http://127.0.0.1:21121/health" -TimeoutSec 2
        if ($health.status -eq "ok") { break }
    } catch { }
    Start-Sleep -Milliseconds 500
}
if ($health.status -ne "ok") { throw "Engine did not become ready; inspect engine.log and engine.err." }
Invoke-RestMethod -Uri "http://127.0.0.1:21121/health"

# End-to-end demo (no LLM required; shipped inside the package)
& $python -m hyper_engine demo

# Agent (reads the model settings from .env)
& $python -m agent_runtime "Load hypergraph-small and describe its communities"

```

- Start-Process 在后台跑引擎，$engine 保存进程对象；失败时查看 engine.log 与 engine.err。
- 交互式 Agent：& $python -m agent_runtime；:reset / :quit 同上。
- .env 自动生效，无需在每个窗口重设 $env:HYPER_*。

引擎运行时可打开 http://127.0.0.1:21121/docs。结束后停止：

```powershell
Stop-Process -Id $engine.Id
```

## 仓库内可选脚本

以下脚本属于源码仓库，不是纯 pip 快速开始的一部分：

| 脚本 | 用途 |
| --- | --- |
| scripts/engine_repl.py | 按工具名与 JSON 参数调用；:tools / :info / :reset / :help / :quit |
| scripts/case_demo.sh | 完整 curl 走查（Windows 需 WSL 或 Git Bash） |
| scripts/demo_hyperagent.py | 经 EngineClient 的仓库内 Python 演示（包内请用 python -m hyper_engine demo） |

```bash
python -m hyper_engine mcp
# or: python -m mcp_service

python -m agent_runtime
# interactive; :reset clears memory, :quit exits
python -m agent_runtime --mode text "…"

```

## 常见问题

- 401：引擎设置了 HYPER_ENGINE_API_KEY，客户端未带同一密钥；EngineClient 读取同一变量（也可来自 .env）。
- Connection refused：客户端 HYPER_ENGINE_URL 的主机与端口须与引擎监听一致。
- "requires a hypergraph"：会话尚无图；先调用 load_hypergraph 或 load_dataset。
- 找不到 hyper_engine init / demo：升级 PyPI 包，或确认已安装包含这些命令的版本。

- [完整环境变量表](https://hypergraphagent.github.io/zh/configuration/)
