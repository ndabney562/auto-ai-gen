# Autonomous AI Agent Generator

A durable control plane for autonomous multi-model engineering agents using OpenAI, Anthropic, and GitHub.

![Python](https://img.shields.io/badge/Python-3.11%2B-0284C7?style=flat-square&labelColor=0F172A)
![Providers](https://img.shields.io/badge/Providers-OpenAI%20%7C%20Anthropic-0284C7?style=flat-square&labelColor=0F172A)
![CI](https://img.shields.io/badge/Checks-pytest%20%2B%20ruff-0284C7?style=flat-square&labelColor=0F172A)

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
