<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/banners/auto-ai-gen-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/banners/auto-ai-gen-light.svg">
  <img alt="Auto AI Gen" src="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/banners/auto-ai-gen-dark.svg" width="100%">
</picture>

<br/>

<p><code>Python · OpenAI · Anthropic · GitHub</code> · <a href="#connected-projects">Connected Projects</a> · <a href="https://github.com/ndabney562">← Noah Dabney</a></p>

</div>

<br/>

<br/>

## Overview

`auto-ai-gen` orchestrates multi-step code generation, independent cross-model review, transactional multi-file patching, bounded automatic repair, and GitHub PR publishing through a durable task queue and state machine.

- **Durable queue and leases:** dependency-aware task scheduling, round-robin phase selection, per-task error budgets, and checkpoint recovery (`orchestrator/task_queue.py`, `orchestrator/checkpoint.py`, `orchestrator/leases.py`).
- **Transactional multi-file engine:** patchset validation, atomic apply, rollback, and crash recovery (`orchestrator/multifile_engineering.py`, `orchestrator/patch_transaction.py`, `orchestrator/recovery.py`).
- **Bounded automatic repair:** automated handling for validation failures, review rejections, CI failures, and integration conflicts (`orchestrator/engineering.py`, `orchestrator/integration.py`, `orchestrator/supervisor.py`).
- **Provider resilience:** OpenAI, Anthropic, and local CLI providers with circuit breakers, health checks, and subscription limit recovery (`providers/openai_provider.py`, `providers/anthropic_provider.py`, `providers/circuit_breaker.py`, `providers/subscription_limits.py`).

## Architecture

```mermaid
flowchart LR
  Queue["Task Queue (task_queue.py)"] --> Loop["Orchestrator Loop & State Machine"]
  Loop --> Exec["Executor & Multi-File Engine"]
  Exec -->|"Implement & Repair"| Providers["Providers (Anthropic, OpenAI, CLI)"]
  Exec -->|"Transactional Patch"| Repo["Git Workspace (patch_transaction.py)"]
  Repo -->|"Validate & Review"| Audit["Audit & Integration"]
  Audit -->|"Open / Merge PR"| GitHub["GitHub Publisher (github_publish.py)"]
```

## Development

Requires Python 3.11+ (`pydantic`, `PyYAML`, `httpx`, `openai`, `anthropic`).

```sh
pip install -e ".[dev]"
pytest
ruff check .
```

## Documentation

- [Supervisor acceptance](docs/supervisor-acceptance.md) and [background supervisor](docs/background-supervisor.md)
- [Durable queue](docs/durable-queue.md) and [queue operations](docs/queue-operations.md)
- [CI repair and interruption](docs/ci-repair-and-interruption.md)
- [Subscription limit recovery](docs/subscription-limit-recovery.md) and [local subscription runner](docs/local-subscription-runner.md)
- [Security boundaries](docs/security-boundaries.md)

<br/>

## Connected Projects

<table width="100%">
  <tr>
    <td width="50%" valign="top"><b>HiveMind (Phone App)</b><br/><sub>Phone-first AI prompt router via Apple Shortcuts</sub><br/><a href="https://ndabney562.github.io/hivemind-app/"><b>Live</b></a> · <a href="https://github.com/ndabney562/hivemind-app">Repository</a></td>
    <td width="50%" valign="top"><b>HiveKit</b><br/><sub>Shared Swift logic & CLI tooling for Hive</sub><br/><a href="https://github.com/ndabney562/hive-kit">Repository</a></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><b>World Simulator</b><br/><sub>Continuous-scale Earth simulation</sub><br/><a href="https://ndabney562.github.io/world-simulator/"><b>Live</b></a> · <a href="https://github.com/ndabney562/world-simulator">Repository</a></td>
    <td width="50%"></td>
  </tr>
</table>

<br/>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/dividers/rule-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/dividers/rule-light.svg">
  <img alt="" src="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/dividers/rule-dark.svg" width="100%">
</picture>

<sub>Part of <a href="https://github.com/ndabney562">Noah Dabney (@ndabney562)</a> · Editorial Engineering Studio</sub>

</div>
