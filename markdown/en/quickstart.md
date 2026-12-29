# Quickstart

Install HypergraphAgent with pip (no source checkout), start the engine in one terminal, and run the demo or Agent via .env.

## Overview

This quick start installs with pip; no source checkout is required. Linux, macOS, and WSL share one Bash/Zsh flow; Windows uses PowerShell. The engine runs in the background, and a .env in your working directory is loaded automatically by the engine, the demo, and the Agent—no per-window export / $env:.

> **Version note**
> hyper_engine init and the built-in hyper_engine demo ship in package releases that include these commands. If pip install --upgrade HypergraphAgent does not recognize them yet, the newer release has not been published to PyPI.

## Requirements

- Python 3.10+ (development often uses 3.11)
- Linux / macOS / WSL, or native Windows (PowerShell)
- Docker is optional; not required for the core path

## Linux / macOS / WSL: Install and configure

```bash
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install --upgrade HypergraphAgent

# Create a starter .env in the current directory
.venv/bin/python -m hyper_engine init
```

Open the generated .env in an editor and set the model gateway:

```dotenv
HYPER_LLM_BASE_URL=https://your-model-provider.example/v1
HYPER_LLM_API_KEY=your-api-key
HYPER_LLM_MODEL=your-model-name
```

- HYPER_LLM_BASE_URL is required for the Agent. HYPER_LLM_API_KEY can stay blank for a local gateway that does not require authentication.
- For the default native mode, choose a model that supports function calling; otherwise use --mode text.
- Keep the generated local defaults (HYPER_ENGINE_HOST=127.0.0.1, HYPER_ENGINE_PORT=21121, empty HYPER_ENGINE_API_KEY) for this quick start.
- .env is read from the current directory or its closest parent. It persists across new terminals; do not commit it to Git.

> **From source**
> From a checkout: pip install -e ".[dev]". Optional: pip install "HypergraphAgent[torch]". HGNN operators use numpy/scipy and do not need torch. See the local development guide.

## Linux / macOS / WSL: Start, demo, and Agent

Run these commands in the same terminal:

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

- The & sends the engine to the background; ENGINE_PID stores its process ID. If health never succeeds, inspect engine.log.
- Interactive Agent: .venv/bin/python -m agent_runtime; :reset clears memory, :quit exits.
- The generated .env is used automatically; there is nothing to export in each new terminal.

While the engine is running, open http://127.0.0.1:21121/docs. When finished, stop the background engine:

```bash
kill "$ENGINE_PID"
```

## Windows (PowerShell): Install and configure

Open one PowerShell window in the directory where you want to keep .env and the demo data:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install --upgrade HypergraphAgent

# Create a starter .env in the current directory
.\.venv\Scripts\python.exe -m hyper_engine init
notepad .env
```

In .env, set the model gateway (same fields and guidance as the Unix flow):

```dotenv
HYPER_LLM_BASE_URL=https://your-model-provider.example/v1
HYPER_LLM_API_KEY=your-api-key
HYPER_LLM_MODEL=your-model-name
```

## Windows (PowerShell): Start, demo, and Agent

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

- Start-Process runs the engine in the background; $engine stores the process object. If it never becomes healthy, inspect engine.log and engine.err.
- Interactive Agent: & $python -m agent_runtime; :reset / :quit as above.
- The generated .env is used automatically; there are no $env:HYPER_* variables to re-enter in each window.

While the engine is running, open http://127.0.0.1:21121/docs. When finished, stop with:

```powershell
Stop-Process -Id $engine.Id
```

## Optional repository scripts

These scripts belong to the source repository and are not part of the pip-only quick start:

| Script | Purpose |
| --- | --- |
| scripts/engine_repl.py | Call tools by name with JSON args; :tools / :info / :reset / :help / :quit |
| scripts/case_demo.sh | Full curl walkthrough (on Windows needs WSL or Git Bash) |
| scripts/demo_hyperagent.py | In-repo Python demo via EngineClient (prefer python -m hyper_engine demo from the package) |

```bash
python -m hyper_engine mcp
# or: python -m mcp_service

python -m agent_runtime
# interactive; :reset clears memory, :quit exits
python -m agent_runtime --mode text "…"

```

## Troubleshooting

- 401: the engine has HYPER_ENGINE_API_KEY set but the client does not; EngineClient reads the same variable (including from .env).
- Connection refused: HYPER_ENGINE_URL host/port must match the engine listener.
- "requires a hypergraph": the session has no graph yet; call load_hypergraph or load_dataset first.
- Unknown hyper_engine init / demo: upgrade the PyPI package, or confirm you installed a release that includes these commands.

- [Full environment variable table](https://hypergraphagent.github.io/en/configuration/)
