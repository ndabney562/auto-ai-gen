<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/banners/auto-ai-gen-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/banners/auto-ai-gen-light.svg">
  <img alt="Auto AI Gen" src="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/banners/auto-ai-gen-dark.svg" width="100%">
</picture>

<br/>

<p><a href="#what-this-is">What This Is</a> · <a href="#how-it-works">How It Works</a> · <a href="#for-developers">For Developers</a> · <a href="https://github.com/ndabney562">← Noah Dabney</a></p>

</div>

> **Retired: early experiment, now replaced by HiveMind.** This code is kept for reference and is no longer developed. The iPhone app for its replacement is [HiveMind](https://github.com/ndabney562/hivemind-app).

## What This Is

**Auto AI Gen** was an experiment in an AI coding assistant that plans, writes and double-checks software updates before anything is published.

- **Checks its own work:** A second AI model reviews every change before anything is published.
- **Safe & reversible:** Every edit is saved cleanly and can be rolled back if a test fails.
- **Built to recover:** It saves its progress so it can pick up after an interruption. This passed offline tests, but it never completed an unattended run with real AI models through a usage-limit reset or a restart.

## How It Works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/diagrams/auto-ai-gen-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/diagrams/auto-ai-gen-light.svg">
  <img alt="How Auto AI Gen works" src="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/diagrams/auto-ai-gen-dark.svg" width="100%">
</picture>


<a id="for-developers"></a>
<details>
<summary><b>For Developers — Technical Architecture, Setup &amp; Tests</b></summary>

<br/>

## Overview

`auto-ai-gen` orchestrates multi-step code generation, independent cross-model review, transactional multi-file patching, bounded automatic repair, and GitHub PR publishing through a durable task queue and state machine.

- **Durable queue and leases:** dependency-aware task scheduling, round-robin phase selection, per-task error budgets, and checkpoint recovery (`orchestrator/task_queue.py`, `orchestrator/checkpoint.py`, `orchestrator/leases.py`).
- **Transactional multi-file engine:** patchset validation, atomic apply, rollback, and crash recovery (`orchestrator/multifile_engineering.py`, `orchestrator/patch_transaction.py`, `orchestrator/recovery.py`).
- **Bounded automatic repair:** automated handling for validation failures, review rejections, CI failures, and integration conflicts (`orchestrator/engineering.py`, `orchestrator/integration.py`, `orchestrator/supervisor.py`).
- **Provider resilience:** OpenAI, Anthropic, and local CLI providers with circuit breakers, health checks, and subscription limit recovery (`providers/openai_provider.py`, `providers/anthropic_provider.py`, `providers/circuit_breaker.py`, `providers/subscription_limits.py`).

## Architecture

Each task moves through saved phases, so a restart resumes from the last one:

1. **Implement:** one AI (Claude or Codex) proposes complete file contents for the requested paths.
2. **Validate:** the proposal becomes a Git commit, and its tests and lint run in a Docker container with no network access.
3. **Review:** the other AI reviews that exact commit. A failed test or a rejected review sends the task back to step 1, for up to three attempts.
4. **Publish:** an approved commit is opened as a pull request, and can merge only after CI passes.

Limits: it edits only Python and Markdown files inside `orchestrator`, `providers`, `tests` and `docs`.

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

</details>

## Connected Projects

- **Local Trainer** — Train smarter AI models on your Mac for $0 · [About](https://github.com/ndabney562/local-trainer)
- **Weekly Cleanup** — 1-minute weekly Mac backup and clutter check-up · [About](https://github.com/ndabney562/weekly-cleanup)
- **Agent Builder** — Hatch a custom AI helper in 9 easy steps · [**Try it**](https://agent-builder.drapery-21-land.workers.dev) · [About](https://github.com/ndabney562/agent-builder)

<br/>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/dividers/rule-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/dividers/rule-light.svg">
  <img alt="" src="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/dividers/rule-dark.svg" width="100%">
</picture>

<sub><a href="https://github.com/ndabney562">Noah Dabney (@ndabney562)</a> · Brooklyn, NY</sub>

</div>
