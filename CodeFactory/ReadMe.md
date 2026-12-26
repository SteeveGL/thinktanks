# 2026-12-26 — Code Factory

## Session overview

Code Factory explores how to turn a `READY` task into a validated patch for
human review. A workflow orchestrator decomposes the task by domain, specialists
plan the work, and a Preflight gate accepts it before execution. A Quality gate
validates the patch before the Factory creates a pull request (PR) in the
project-management system. Human PR comments return to the Factory for adjustment.

**Status: NOT IMPLEMENTED.** This session documents the concept and proposed
design, not an approved implementation plan.

## Roles

**PROPOSED / NOT IMPLEMENTED (CF-P09).** These role boundaries need an
authorization model before use.

| Role | Controls | Proposed authority and boundary |
| --- | --- | --- |
| Developer / Project Manager | Issue and PR | May create and edit issue content and manage issue and PR status and review and merge decisions. This role cannot directly control internal agents, plans, gates, retries, or inference routing. |
| Platform Administrator | Modules and Cluster | Manages module configuration, Issue Gateway and Model Gateway adapter registration, credentials, deployment, cluster scaling, runtime health, and operational controls. |

See [the full role boundaries](./Summary.md#roles) and
[CF-P09](./Decisions.md#proposed-decisions).

## Files

| File | Purpose |
| --- | --- |
| [Summary.md](./Summary.md) | Authoritative lifecycle, role boundaries, and open design questions |
| [Thoughts.md](./Thoughts.md) | Chronological exploration and alternatives |
| [Decisions.md](./Decisions.md) | Explicit decisions, unapproved proposals, and questions to raise next |

See the [workflow graph](./Summary.md#workflow-graph) for the end-to-end flow.
The [proposed modular architecture schema](./Summary.md#proposed-modular-architecture-schema)
separates the [three core modules](./Summary.md#core-modules): Issue Gateway
([GitHub Issues](./Summary.md#first-provider-adapter-github-issues) as its first
provider adapter), Agents, and Model Gateway. Each has its own public API and
configuration boundary.

## Infrastructure and operations

**PROPOSED / NOT IMPLEMENTED.** Kubernetes is Code Factory's first
infrastructure target. The [stack ranking](./Summary.md#kubernetes-first-infrastructure)
puts LangGraph + Temporal on Kubernetes first for evaluation, followed by
LangGraph + Dapr Workflow and LangGraph + Kubernetes Jobs/PostgreSQL checkpoints.
Azure Durable Functions is not a Kubernetes-first recommendation.

[LangGraph](./Summary.md#agent-runtime-and-durable-control-plane) is the primary
agent runtime inside Agents. It executes graph nodes, routes agents,
coordinates tools and inference, and maintains graph checkpoints. Temporal, if
adopted, is a hidden durable control plane outside the three core modules. It
dispatches bounded LangGraph activities and manages scheduling, history, timers,
and human waits without executing graph nodes or routing agents.

Under the [proposed retry policy](./Summary.md#idempotency-and-finite-retries),
Temporal retries only retryable infrastructure or activity failures.
Application-level failures go to revision or blocking, not automatic retry.
LangGraph may retry model or tool calls within limits; agent work budgets
persist across restarts of either runtime.

The independent [Management Portal](./Summary.md#management-portal) uses Code
Factory APIs, status projections, and telemetry, not the Temporal or Dapr UI.

[Thinktank session index](../README.md#sessions)
