# Summary — Code Factory

*Single source of truth for this session.*

Session: [Overview](./ReadMe.md) · [Exploration](./Thoughts.md) ·
[Decision log](./Decisions.md).

Code Factory takes a task already marked `READY` and produces a validated patch
for human review. **Status: NOT IMPLEMENTED.** The lifecycle records the
user-supplied concept; the detailed workflow, architecture, and operating
policies are proposals, not approved implementation decisions.

The user's current instruction is explicit: **nothing is resolved; every
`CF-D` and `CF-P` entry remains open.** The `CF-D` prefix identifies a concept
stated in the supplied workflow, not an accepted decision. Final decision
authority, approvers, and approval evidence remain TBD.

## Workflow graph

The proposed flow separates application-level rework from infrastructure
recovery. Agents route recorded outcomes to the next stage, authorized
revision, or blocking. Only the infrastructure failure path below can trigger
an automatic Temporal retry.

```mermaid
flowchart TD
    READY["Ready task"]
    INTAKE["Workflow orchestrator intake and decomposition"]
    PLAN["Specialist plan"]
    PREFLIGHT{"Preflight gate verdict on plan"}
    PLAN_REVISION{"Plan revision authorized and within budget?"}
    EXECUTION["Execute accepted work items"]
    WORK_ITEM_QUALITY{"Quality gate verdicts per work item"}
    INTEGRATION["Assemble validated work item outputs and check patch"]
    QUALITY{"Integrated Quality gate verdict"}
    QUALITY_REVISION{"Allowed rework within remaining budget?"}
    PR["Create or update PR"]
    HUMAN["Human review"]
    FEEDBACK{"Comment triage"}
    MERGE["Human-approved merge"]
    BLOCKED["Blocked"]
    READY --> INTAKE
    INTAKE --> PLAN
    PLAN --> PREFLIGHT
    PREFLIGHT -->|"Accept"| EXECUTION
    PREFLIGHT -->|"Revise"| PLAN_REVISION
    PREFLIGHT -->|"Block"| BLOCKED
    PLAN_REVISION -->|"Yes"| PLAN
    PLAN_REVISION -->|"No"| BLOCKED
    EXECUTION -->|"Patch and evidence"| WORK_ITEM_QUALITY
    EXECUTION -->|"ABORTED, BLOCKED, or REJECTED"| BLOCKED
    WORK_ITEM_QUALITY -->|"All required work items pass"| INTEGRATION
    WORK_ITEM_QUALITY -->|"Revise"| QUALITY_REVISION
    WORK_ITEM_QUALITY -->|"Block"| BLOCKED
    INTEGRATION --> QUALITY
    QUALITY -->|"Pass"| PR
    QUALITY -->|"Revise"| QUALITY_REVISION
    QUALITY -->|"Block"| BLOCKED
    QUALITY_REVISION -->|"In-scope fix"| EXECUTION
    QUALITY_REVISION -->|"Plan change needed"| PLAN_REVISION
    QUALITY_REVISION -->|"Cannot proceed"| BLOCKED
    PR --> HUMAN
    HUMAN -->|"Authorized human approval"| MERGE
    HUMAN -->|"Comments"| FEEDBACK
    FEEDBACK -->|"In scope and acceptance still valid"| EXECUTION
    FEEDBACK -->|"New acceptance needed"| PLAN_REVISION
    FEEDBACK -->|"Needs input or authority"| BLOCKED
    FEEDBACK -->|"No change"| HUMAN
```

If Temporal is adopted, this recovery path applies to a failed activity at any
stage. Replay an already recorded final result instead of rerunning the work.

```mermaid
flowchart LR
    FAILURE["Activity failed with no final result to replay"]
    ELIGIBLE{"Retryable infrastructure or activity failure,<br/>safe after reconciliation and within budget?"}
    RETRY["Retry the affected activity from its checkpoint"]
    BLOCK["Block and record the reason"]
    FAILURE --> ELIGIBLE
    ELIGIBLE -->|"Yes"| RETRY
    ELIGIBLE -->|"No"| BLOCK
```

See [Idempotency and finite retries](#idempotency-and-finite-retries) for the
retry, rework, and budget rules.

## Lifecycle

- **OPEN / NOT RESOLVED — Intake and planning (CF-D01):** The supplied concept
  says a `READY` task enters Code Factory, the workflow orchestrator decomposes
  it by domain, and specialized agents plan the resulting work.
> *Resume:* `READY` is the intake condition, not Preflight acceptance. Who
> sets it and what it guarantees remain open.

- **OPEN / NOT RESOLVED — Preflight before execution (CF-D02):** The supplied
  concept says the Preflight gate accepts planned tasks before agents execute
  them, and agents execute only matching accepted work.
> *Resume:* The Preflight gate reviews the plan, not the eventual patch.
> Whether it accepts tasks individually or accepts a coordinated plan is open.

- **OPEN / NOT RESOLVED — Quality before publication (CF-D03):** The supplied
  concept says the Quality gate validates executed work before Code Factory
  creates a PR in the project-management system.
> *Resume:* Quality validation precedes publication and does not stand for
> human approval or merge. The PR provider and publication permissions are open.

- **OPEN / NOT RESOLVED — Human feedback returns for adjustment (CF-D04):**
  The supplied concept says human PR comments return to Code Factory for
  adjustment.
> *Resume:* The PR is not the end of the Factory's work. Comment disposition,
> rework routing, and who closes the review loop remain open.

## Component boundaries

These are workflow responsibilities, not additional core modules or a choice
of services or permissions.

| Role or boundary | Responsibility | Handoff |
| --- | --- | --- |
| Source task | Supplies the `READY` task and its requirement context. | Task identity and context to the workflow orchestrator. |
| Workflow orchestrator | Decomposes work by domain and coordinates planning, execution, gates, and feedback. Coordination does not confer authority to issue gate verdicts. | Domain work to planners; accepted work to execution; results to the Quality gate. |
| Specialized planners | Plan domain work and identify overlaps, dependencies, and acceptance criteria. | Planned tasks to the Preflight gate. |
| Preflight gate | Decides whether the planned work can proceed. | Acceptance or reasons the work cannot proceed. |
| Executing agents | Carry out accepted tasks and report what changed and what checks ran. | Patch and execution evidence to the Quality gate. |
| Quality gate | Validates the resulting patch against the accepted work. | Validation verdict and any unmet criteria. |
| Project-management integration | Publishes the PR after validation and brings review comments back to the Factory. | PR reference to the Factory; comments with their review context for adjustment. |
| Human reviewers | Review the PR and comment on the result. | Feedback, not automatic authorization to expand scope. |

## Roles

**Status: PROPOSED / NOT IMPLEMENTED (CF-P09).** The role boundaries below need
an authorization model that defines identities, permissions, auditing, and
enforcement. They are not approved access controls.

| Role | Control boundary | Proposed authority |
| --- | --- | --- |
| Developer / Project Manager | Issue and PR | Can create and edit issue content and manage issue and PR status and review and merge decisions. Cannot directly control internal agents, plans, gates, retries, or inference routing. |
| Platform Administrator | Modules and Cluster | Manages module configuration, Issue Gateway and Model Gateway adapter registration, credentials, deployment, cluster scaling, runtime health, and operational controls. |

## State model

This proposed model tracks the parent task through its current patch and review
iteration. `READY` is the only supplied status name. The other labels describe
Factory milestones, not project-management statuses or per-agent states. How
multiple domain tasks qualify a parent task to advance is open.

| State | Meaning and proposed transition |
| --- | --- |
| `READY` | Eligible for intake. The Factory starts `PLANNING` when it takes the task. |
| `PLANNING` | The workflow orchestrator and specialists prepare domain plans. A draft plan moves to `PREFLIGHT_REVIEW`. |
| `PREFLIGHT_REVIEW` | `ACCEPT` moves the reviewed work to `ACCEPTED`. `REVISE` returns to `PLANNING` if rework is authorized and within budget; `BLOCK` or unavailable rework puts the stage in `BLOCKED`. |
| `ACCEPTED` | The Preflight gate has accepted the plan revision. Matching work can enter `EXECUTING`. |
| `EXECUTING` | Agents carry out the accepted work. A patch and its evidence move to `QUALITY_REVIEW`; application-level outcomes such as `ABORTED`, `BLOCKED`, or `REJECTED` stop progression and record a blocker. |
| `QUALITY_REVIEW` | An integrated Quality gate `PASS` moves the patch to `VALIDATED`. `REVISE` routes to a bounded in-scope fix in execution or an authorized plan revision; `BLOCK` or unavailable rework puts the stage in `BLOCKED`. |
| `VALIDATED` | The specific patch passed the Quality gate. Enter `PR_IN_REVIEW` only once the project-management system confirms publication of that patch. If publication fails, record the failure without claiming a PR was created or updated. |
| `PR_IN_REVIEW` | The published revision awaits human review. Comments needing a change move the iteration to `ADJUSTMENT_PENDING`. A reply alone need not start another iteration. |
| `ADJUSTMENT_PENDING` | Use the accepted plan for adjustments it still covers; return to `PLANNING` and the Preflight gate if the adjustment changes approved scope or criteria. If intent or authority is unclear, wait in `BLOCKED`. |
| `BLOCKED` | Progress is paused with a reason and a named decision or missing input. Resume at the affected stage when the blocker is cleared; a block never substitutes for either gate. |

In this model a revised plan cannot borrow an earlier Preflight acceptance, and
a revised patch cannot borrow an earlier Quality gate verdict. Retrying a
failed activity does not itself advance the stage or replace a verdict. Merge
automation, closure, cancellation, and external status mappings have not been
defined.

## Traceability

The proposed trace should answer: **What was requested, what was accepted,
what was validated, and which review comment led to which change?**

| Record | What it links |
| --- | --- |
| Source task | Stable task reference and the revision or snapshot used at intake. |
| Domain task and plan | Parent task, domain and task identity, plan revision, dependencies if any, and acceptance criteria. |
| Preflight verdict | Accepted or returned plan revision, decision owner, outcome, and rationale. |
| Execution and Quality evidence | Accepted plan, patch revision, checks and outcomes per criterion, and the Quality gate verdict for that exact patch. Unrun checks are not passing evidence. |
| PR and review feedback | Source task, PR reference, published revision, comment reference and reviewed revision, disposition, and resulting change or follow-up reference. |

Keep those links across iterations so a reviewer can trace a comment to both the
original and revised patches. Record references rather than copying sensitive
task, comment, or log content unnecessarily. Storage, retention, and source-of-truth
ownership are open; this is not a schema choice.

## PR feedback loop

The supplied flow returns human comments to the Factory. The following routing
is proposed:

1. Associate each comment with its PR and the revision the reviewer saw. If its
   intent or applicability to the current patch is unclear, ask before editing.
2. For a change still covered by the accepted plan, send it to the relevant
   specialists with the comment context. If the change alters scope, criteria,
   or a cross-domain contract the plan depended on, revise the plan and take it
   back through the Preflight gate. Do not assume a comment authorizes new work.
3. Run the revised patch through the Quality gate before publishing it. Link
   the response or follow-up to the comment and the new evidence. If no edit is
   needed, record the answer or disposition instead of starting a new run.

For example, a request to correct behavior already covered by an accepted
criterion could return to execution and then the Quality gate. A request for new
behavior would need a scope decision and, if taken on, a revised plan and another
Preflight review.
Whether to update the same PR or open a follow-up, who can resolve a thread, and
when review is complete still need decisions.

## Proposed modular architecture schema

**Status: PROPOSED / NOT IMPLEMENTED.** This schema and its operating policies
are tracked under [CF-P05 through CF-P11](./Decisions.md#proposed-decisions).
GitHub Issues is the proposed first provider adapter for issue intake, not a
required provider. Storage and serialization remain open.
The schema borrows dependency ordering, bounded retries, and resumable
checkpoints from DualPhaseCoding. Code Factory adds separate decisions at the
Preflight and Quality gates and keeps the evidence chain through PR publication
and human feedback.

### Core modules

```mermaid
flowchart TB
    ISSUE["Core module 1<br/>Issue Gateway"]
    subgraph AGENTS_MODULE ["Core module 2: Agents"]
        WORKFLOW["AgentWorkflow public API"]
        LANGGRAPH["LangGraph: primary runtime<br/>agents, tools, inference, graph checkpoints"]
        WORKFLOW --> LANGGRAPH
    end
    MODEL["Core module 3<br/>Model Gateway"]
    TEMPORAL["Temporal (optional)<br/>hidden durable control plane"]

    ISSUE -->|"Ticket and TicketEvent"| WORKFLOW
    TEMPORAL -.->|"Dispatch bounded LangGraph activities behind AgentWorkflow"| AGENTS_MODULE
    LANGGRAPH -->|"InferenceRequest"| MODEL
    MODEL -->|"InferenceResponse"| LANGGRAPH
```

**Three core logical modules:**

- **Issue Gateway:** Binds source providers via provider adapters (GitHub Issues first; Jira, Azure DevOps, and Linear in the future), normalizes `Ticket` and `TicketEvent`, and owns replay rules. Public API: `IssueGateway`.
- **Agents:** Orchestrates planning, execution, revision-bound gates, `AgentWorkItem` handoffs, and Factory state/evidence. The workflow orchestrator coordinates gates without issuing verdicts. Public API: `AgentWorkflow`.
- **Model Gateway:** Routes model requests, translates backends, and manages `InferenceRequest`/`InferenceResponse` records. No Factory transitions, gate authority, or publication authority. Public API: `ModelGateway`.

Additional dependency: `RepositoryWorkspacePort` supports Agents for workspace, gate evaluation, state storage, and PR review—it is not a core module or issue provider adapter. Temporal is optional infrastructure outside the three core modules.

### Agent Runtime and Durable Control Plane

LangGraph is the proposed primary workflow orchestrator and agent runtime inside
the Agents core module. It coordinates specialist agents, tools, Model Gateway
calls, and graph checkpoints, and returns bounded results. Through
`AgentWorkflow`, it coordinates planning, execution, revision-bound gates, and
feedback without taking decision authority away from either gate.

Temporal dispatches bounded LangGraph activities but does not execute graph
nodes or route individual agents; LangGraph does both. Temporal is an optional,
hidden durable control plane behind Code Factory. It operates outside the three
core modules, not as a fourth module or an implementation of the Issue Gateway
or Model Gateway. It handles durable scheduling, history, timers, human waits,
and [retries of infrastructure or activity failures](#idempotency-and-finite-retries);
it does not override Factory budgets or gates. Temporal child workflows, if
used, group the bounded activities rather than run the graph. Adopt it only if
cross-process durability or human waits justify the added control plane.

### Component flow

```mermaid
flowchart TD
    SOURCE["GitHub Issues"]
    FUTURE["Jira, Azure DevOps, Linear, and other provider placeholders"]
    subgraph ISSUE_MODULE ["Issue Gateway"]
        GITHUB["GitHub Issues provider adapter (first)"]
        ADAPTERS["Future issue provider adapters"]
        REGISTRY["Provider adapter registry"]
        ISSUE_API["IssueGateway public API"]
    end
    subgraph AGENTS ["Agents"]
        WORKFLOW["AgentWorkflow public API"]
        LANGGRAPH["LangGraph: primary workflow orchestrator and agent runtime"]
        PLANNER["Domain planners"]
        GATES["Preflight and Quality gates via GateProvider"]
        EXECUTOR["Execution agents"]
    end
    subgraph MODEL_MODULE ["Model Gateway"]
        MODEL_API["ModelGateway public API"]
    end
    MODELS["Configured model backends"]
    WORKSPACE["RepositoryWorkspacePort"]
    REPO_ADAPTER["RepositoryAdapter: PR review"]
    REPO["Target repository"]
    REVIEW["PR review surface and humans"]
    TRACE["Factory state and trace"]
    TEMPORAL["Temporal: optional hidden durable control plane"]

    SOURCE -->|"Issue snapshots and changes"| GITHUB
    GITHUB -->|"TicketProviderAdapter"| ISSUE_API
    FUTURE -.-> ADAPTERS
    ADAPTERS -.-> ISSUE_API
    ISSUE_API -->|"Resolve configured source binding"| REGISTRY
    REGISTRY -.-> GITHUB
    REGISTRY -.-> ADAPTERS
    TEMPORAL -.->|"Dispatch bounded LangGraph activities behind AgentWorkflow"| AGENTS
    WORKFLOW -->|"Reconcile source or read task"| LANGGRAPH
    LANGGRAPH -->|"Read tickets and changes"| ISSUE_API
    ISSUE_API -->|"Ticket and TicketEvent"| LANGGRAPH
    LANGGRAPH -->|"AgentWorkItem briefs for WorkItems"| PLANNER
    PLANNER -->|"Work item plans and criteria"| LANGGRAPH
    LANGGRAPH -->|"Plan for Preflight gate; patch and evidence for Quality gate"| GATES
    GATES -->|"GateVerdict"| LANGGRAPH
    LANGGRAPH -->|"InferenceRequest"| MODEL_API
    MODEL_API -->|"InferenceResponse"| LANGGRAPH
    MODEL_API <-->|"Backend-specific requests and results"| MODELS
    LANGGRAPH -->|"Dispatch only with matching Preflight acceptance"| WORKSPACE
    WORKSPACE -->|"Scoped workspace"| EXECUTOR
    EXECUTOR -->|"Patch and check results"| WORKSPACE
    WORKSPACE -->|"ExecutionEvidence"| LANGGRAPH
    LANGGRAPH -->|"Assemble validated outputs"| WORKSPACE
    WORKSPACE -->|"Resolve base and assemble patch"| REPO
    REPO -->|"Immutable revision references"| WORKSPACE
    WORKSPACE -->|"Integrated patch"| LANGGRAPH
    LANGGRAPH -->|"Publish only after integrated Quality gate passes"| REPO_ADAPTER
    REPO_ADAPTER -->|"Create or update PR"| REVIEW
    REVIEW -->|"Publication confirmation and human comments"| REPO_ADAPTER
    REPO_ADAPTER -->|"PR and Feedback"| LANGGRAPH
    LANGGRAPH -->|"Persist transitions, evidence references, and budget usage"| TRACE
    TRACE -->|"Restore checkpoint and remaining budgets"| LANGGRAPH
```

LangGraph is the workflow orchestrator and agent runtime inside Agents. It
coordinates Factory transitions, specialist agents, tools, Model Gateway calls,
graph checkpoints, and bounded results delivery, but has no authority over gate
decisions or human review. Temporal dispatches bounded LangGraph activities but
does not execute graph nodes or route individual agents. The ticket provider
owns the source issue and its upstream status; the Issue Gateway maps intake
eligibility to `READY` without writing that status back. The configured PR
surface, in or linked to project management, owns publication facts and review
comments; there is only one publication path.

### Record contracts and versions

Each record carries `schema_version` (format version for its record kind), a
stable `id`, and a positive integer `revision` (starts at 1 and increases for
that record). A reference names `kind`, `id`, and `revision`. Keep prior
revisions addressable. Plans are immutable per revision; verdicts and evidence
are append-only records. Provider source and comment revisions and repository
revisions are separate from Factory record revisions. Interface requests and
results also declare `schema_version`; an unsupported version or unknown
required enum blocks the affected stage rather than silently translating it.

| Record | Required contract and stage-dependent fields |
| --- | --- |
| `Ticket` | Canonical upstream issue snapshot: stable provider-instance, project scope and item identity, `source_revision`, source locator, requirement snapshot reference, and mapped intake eligibility. Source revisions are opaque provider or retained snapshot references, not Factory milestone states. |
| `TicketEvent` | Canonical upstream change: source and ticket identity, event kind (`ticket.changed` or `ticket.comment.changed`), affected subject and revision, and any upstream delivery ID and occurrence time. Carry a snapshot or a reference that resolves to the exact observed revision. An event prompts reconciliation; it is neither an `AgentWorkItem` nor authorization to edit. PR review comments remain `Feedback`. |
| `Task` | Factory parent record. Stable source identity (provider namespace, project scope, item ID), `source_revision`, pinned `Ticket` and requirement snapshot references, repository and target reference, `iteration`, and `state`. Pin the source snapshot and gate and retry policy versions for the iteration. Keep budget limits and usage for that iteration in durable Factory state. Add links to the active plan, patch and PR as these become available; record a blocker when blocked. |
| `WorkItem` | Parent `task_id` and `iteration`, a `work_item_key` unique in the plan, domain and owner, blocking dependency keys, criterion IDs, and `state`. After acceptance, bind the work item to `plan_ref`; pin each dependency's exact validated output before marking the work item `READY`. Record output, evidence and verdict references as produced, or a blocker when blocked. |
| `AgentWorkItem` | Role-specific handoff tied to the Factory task and iteration, with a work item or coordinated scope, the role and objective, pinned inputs, allowed scope, and expected output or evidence. Execution handoffs carry the exact plan and matching Preflight verdict references. This does not replace the parent `Task` or its `WorkItem` state. |
| `InferenceRequest` | Correlation to the calling `AgentWorkItem`, purpose, immutable input references, requested output contract, pinned routing and model configuration, call limits, and logical call key. It requests model output, not repository or ticket actions. |
| `InferenceResponse` | Correlated request reference, outcome, resolved backend/model identity and version as available, and either the output with usage metadata when available or a normalized error. A timeout or invalid output is not a successful response. Model output is not a `GateVerdict` or execution evidence by itself. |
| `Plan` | Task ID and pinned source revision, repository, target and base revision, allowed scope and constraints, required work item plans keyed by `work_item_key`, dependency edges, shared contracts, and named work item and integration criteria with required checks. The Preflight gate reviews this coordinated plan revision, not a mutable list of work items. |
| `GateVerdict` | Gate (`PREFLIGHT` or `QUALITY`), `plan_ref`, evaluator identity and provider/model version as applicable, gate policy version, outcome and rationale, and findings with evidence or criterion references where applicable. Preflight outcomes: `ACCEPT`, `REVISE`, `BLOCK`. Quality also requires the exact patch and evidence references and a scope of `WORK_ITEM` (with work item key) or `INTEGRATION`; outcomes: `PASS`, `REVISE`, `BLOCK`. |
| `ExecutionEvidence` | Task and iteration, work item key or integration scope, logical attempt ID, plan and matching Preflight verdict references, base and pinned input references, and the exact immutable patch if produced. Include changes or artifact references and results by check and criterion (`PASS`, `FAIL`, `NOT_RUN`, `ERROR`), with log references or reasons for missing results. Failed attempts can have evidence without a patch. |
| `PR` | Factory PR ID reserved before publication, task ID, destination scope, and requested patch with its matching integrated Quality gate verdict. State is `PENDING` until confirmed `OPEN`. On confirmation add the external PR reference and confirmed published revision. During an update keep the last confirmed revision distinct from the requested one; advance it only on confirmation. Keep the patch and verdict history across updates. |
| `Feedback` | PR and upstream comment references, comment revision, reviewer reference, reviewed patch revision when known, context reference, and state. Record the disposition and rationale, plus the routed work item, iteration or follow-up when applicable. Missing or ambiguous review context cannot authorize an edit. |

References should be sufficient for traceability without copying sensitive task,
comment, or log content. The physical state store and retention policy are open.

### Key events

These are logical event names and payloads, not a requirement for a message
broker. A notification is not a gate verdict or authority to edit.

| Owner | Event | Canonical payload and meaning |
| --- | --- | --- |
| Issue Gateway | `ticket.changed`, `ticket.comment.changed` | `TicketEvent` for an upstream issue or issue-comment change. Issue changes include creation and changes to intake eligibility. Agents reconcile and confirm current eligibility before intake. |
| Agents | `task.intake.confirmed` | `Task` referencing the exact `Ticket` snapshot accepted for planning, not Preflight acceptance. |
| Agents | `preflight.decided`, `quality.decided` | `GateVerdict` for the exact plan or patch and evidence reviewed. An execution result is recorded separately as `ExecutionEvidence` (`execution.recorded`). |
| Agents | `pr.confirmed` | `PR` only after the configured review surface confirms the patch revision it published. |
| Agents | `review.feedback.received` | `Feedback` from the PR review surface, including the comment revision and review context for triage. |
| Model Gateway | `inference.resolved` | Correlated `InferenceResponse` for a recorded success or known failure. Unknown outcomes remain subject to reconciliation. |

### Replaceable interfaces

Public APIs are logical contracts between modules or with authorized callers;
they need not be network endpoints. Provider adapter interfaces are separate.

| Interface | Logical operations and guarantees |
| --- | --- |
| `IssueGateway` (public) | `readReady(source, cursor)` lists eligible `Ticket` snapshots, `readTicket(ticketId, sourceRevision)` reads an exact snapshot, and `readEvents(source, cursor)` yields normalized `TicketEvent` records. `source` selects a configured provider instance and project scope. Cursor and revision references are opaque to Agents. No ticket status write-back is proposed here. |
| `AgentWorkflow` (public) | `reconcileSource(source)` asks Agents to check a configured source through `IssueGateway`; `readTask(taskId)` returns the `Task` and its trace references to authorized callers. No direct execution request, raw provider input, or caller-supplied gate outcome is accepted. |
| `TicketProviderAdapter` (provider adapter) | `fetchReady(source, cursor)`, `fetchTicket(ticketId, sourceRevision)`, and `readChanges(source, cursor)` supply snapshots and changes to the Issue Gateway. An adapter that supports push delivery also normalizes verified deliveries into the same event contract. It owns provider auth, status mapping, and conversion of native identities and errors; the Issue Gateway selects the adapter and enforces canonical identity, revision, and replay rules. An exact read cannot substitute the latest snapshot for a missing historical one. |
| `ModelGateway` (public) | `infer(request, key)` consumes an `InferenceRequest` and returns a correlated `InferenceResponse`, or a normalized failure or unknown outcome. Replays reconcile or return the same recorded result. No silent switch of model or configuration on retry. A model-backed gate evaluator still makes its own revision-bound verdict under the gate policy. |
| `RepositoryWorkspacePort` | Agents use `resolveBase(target)` and `integrate(base, workItemOutputs, key)` for immutable repository revisions and the workspace operations below for scoped execution. The port makes no ticket or PR writes. `RepositoryAdapter` can supply its repository operations without making PR publication part of the port. |
| `RepositoryAdapter` | `createPR(destination, factoryPrId, patch, key)` and `updatePR(externalPr, patch, expectedHead, key)` publish to one review surface. An update cannot overwrite a concurrent head change. `readPR` reconciles by external reference or create key; `readFeedback` returns normalized comment revisions and review context. |
| `WorkspaceAdapter` | Supplies the workspace operations of `RepositoryWorkspacePort`. `prepare(base, pinnedInputs, scope, key)` returns a scoped workspace handle; `collectEvidence(handle, attempt)` identifies the patch and actual check results; `release(handle, key)` relinquishes the workspace without discarding retained evidence. It cannot widen scope or publish a PR. |
| `GateProvider` | `preflight(plan, policyVersion, key)` and `quality(plan, scope, patch, evidence, policyVersion, key)` return a `GateVerdict` for exactly those inputs. Neither operation edits the repository, publishes a PR, or advances Factory state. A service error or missing verdict is not acceptance. |

Adapters translate provider details at the boundary; their normalized results
distinguish confirmed success, retryable failure, conflict, denial, and unknown
outcome. Replacement must preserve identity and revision semantics as well as
operation guarantees. If an adapter cannot confirm a revision, reconcile an
uncertain write, or enforce an update precondition, the stage blocks instead of
falling back to an unguarded write.

### Provider adapter registry

- **Registration:** A `TicketProviderAdapter` declares a stable adapter ID, its
  version, the contract version it supports, and its capabilities. Listing
  eligible tickets, exact snapshot reads, and change-feed reads are required;
  verified push delivery is optional.
- **Source binding:** Each configured `source` selects one adapter ID and version
  and supplies the provider instance and scope, `READY` mapping, delivery mode,
  and credential reference. Multiple sources may reuse one registration, but
  their cursors and delivery IDs remain scoped to the source.
- **Validation:** Reject duplicate registrations for the same ID and version.
  Do not enable a source bound to an unknown adapter, an incompatible contract,
  or an adapter missing capabilities required by the binding. Do not silently
  fall back to another provider.

### First provider adapter: GitHub Issues

GitHub Issues is the first proposed Issue Gateway provider adapter and registry
entry (CF-P06). Jira, Azure DevOps, Linear, and other providers are placeholders,
not available adapters. Future provider adapters must satisfy the same contract
without changes to Agents.

- Configure a GitHub instance and repository scope for issue intake. Use stable
  repository and issue IDs for identity; keep the issue number and URL as
  locators. Exclude pull requests and comments on them from ticket intake.
  Map an explicitly configured issue label or project status to `READY`; a
  missing or ambiguous mapping does not make an issue eligible.
- Normalize polled issue changes or verified issue and issue-comment webhook
  deliveries to the same `TicketEvent` contract. Scope delivery IDs to the
  configured source and keep exact snapshot references for versions the Factory
  consumes. If needed, retain a snapshot rather than assuming a GitHub timestamp
  uniquely identifies a retrievable version. Confirm current eligibility before
  intake; duplicate or delayed events cannot start duplicate work or replace a
  newer confirmed snapshot.
- Keep the issue provider adapter's credentials and issue permissions separate
  from workspace and PR publication permissions. A GitHub issue can point to
  a change in a separately configured repository. Conversely, a Jira ticket
  may lead to a GitHub PR without the Jira adapter handling any GitHub PR
  operations.

### Kubernetes-first infrastructure

**PROPOSED / NOT IMPLEMENTED (CF-P08).** Kubernetes is Code Factory's first
infrastructure target. This ranking recommends a stack to evaluate first; it
does not select a durable control plane.

| Rank | Stack | Rationale |
| --- | --- | --- |
| 1 | LangGraph + Temporal on Kubernetes | First to evaluate if workflows need durable history, infrastructure recovery and retries, timers, or human waits. Temporal handles those concerns without taking over graph execution. |
| 2 | LangGraph + Dapr Workflow | Alternative durable control plane, especially if Dapr is already operated. Evaluate the added runtime and state-store requirements. |
| 3 | LangGraph + Kubernetes Jobs/PostgreSQL checkpoints | Jobs run bounded work and PostgreSQL stores LangGraph checkpoints. Code Factory would own coordination and any durable waits and recovery beyond what Jobs and checkpoints provide. |

Azure Durable Functions is not a Kubernetes-first recommendation; it targets
the Azure Functions runtime rather than the deployment model being evaluated
here.

### Deployment and configuration

On Kubernetes, the modules can share a runtime or be deployed separately.
Topology, transport, storage engine, and durable control-plane adoption remain
open. Temporal, if adopted under CF-P08, would wrap `AgentWorkflow`, not sit in
the ticket or inference paths. Configuration and permission boundaries apply
regardless of topology:

- **Issue Gateway:** Owns registry entries, source bindings, ticket
  credentials, and intake delivery settings. Ticket access does not confer
  workspace or PR publication permissions.
- **Agents:** Owns workflow state and trace configuration, gate and retry
  policies, and the selection of workspace, repository target, and PR review
  surface. Scope workspace rights to accepted work and keep PR publication
  credentials separate from both workspace and issue intake credentials.
- **Model Gateway:** Owns routing profiles, backend/model configuration,
  call limits, and model credentials. Agents select a configured profile
  without receiving backend credentials; model backends receive neither ticket
  credentials nor workspace or PR publication permissions.

### Management Portal

**PROPOSED / NOT IMPLEMENTED (CF-P10).** The independent Management Portal
gives the Platform Administrator access to status and operational controls.
It uses Code Factory APIs, status projections, and telemetry—not the Temporal
UI or a Dapr UI—to show Factory state, task progress, gate verdicts, execution
evidence, and retry or blocker status. It does not depend on whether a durable
control plane is adopted. Operational requests go through authorized Code
Factory APIs; the portal does not route agents, issue gate verdicts, or bypass
gates.

### State enums and transition invariants

| Record | States and allowed progression |
| --- | --- |
| `Task` | `READY` → `PLANNING` → `PREFLIGHT_REVIEW` → `ACCEPTED` → `EXECUTING` → `QUALITY_REVIEW` → `VALIDATED` → `PR_IN_REVIEW`. When rework is authorized and within budget, a Preflight gate `REVISE` returns to `PLANNING`; an integrated Quality gate `REVISE` returns to `EXECUTING` for an in-scope fix or to `PLANNING` for a plan change. `PR_IN_REVIEW` enters `ADJUSTMENT_PENDING` for actionable feedback, then `ACCEPTED` if acceptance is still valid or `PLANNING` if it needs a new authorized plan. A blocked stage enters `BLOCKED` and resumes only as described below. |
| `WorkItem` | `PENDING` → `READY` → `EXECUTING` → `QUALITY_REVIEW` → `VALIDATED`. `READY` requires accepted scope and all dependency outputs pinned and validated. In-scope `REVISE` returns the work item to `READY` if its inputs are still valid and rework budget remains. Invalidated inputs return affected work items to `PENDING`; a direct or inherited blocker enters `BLOCKED`. |
| `PR` | `PENDING` → `OPEN` on confirmed creation at the requested patch revision. A subsequent update leaves the PR `OPEN` at its last confirmed revision until the provider confirms the new one. The schema does not automate merge or closure. |
| `Feedback` | `RECEIVED` → `NEEDS_INPUT`, `NO_CHANGE`, `ROUTED`, or `SUPERSEDED`. `NEEDS_INPUT` can return to `RECEIVED` after clarification. A newer comment revision is separately triaged; an older unresolved revision can become `SUPERSEDED` but must not undo an already recorded route. |

- The dependency graph must be acyclic and refer only to work items in the plan.
  Reject unknown dependencies or cycles before dispatch. Preflight acceptance
  binds to the exact plan revision (including source, base, scope, and criteria);
  a change to any of those inputs requires a new plan revision and Preflight review.
- A work item validates only with a Quality gate `PASS` for its exact plan, input
  pins, patch, and evidence. When an output changes, invalidate acceptance
  of that output for consumers and re-evaluate its transitive dependents.
  Reuse an unaffected work item result only when the plan, base, input pins,
  patch, and applicable gate policy still match; record the reused
  references. Keep obsolete results as history, not current proof.
- Assemble only after every required work item has valid evidence and a matching
  Quality gate `PASS`. Run the integration checks on the assembled patch and use
  the same evidence contract. The parent enters `VALIDATED` only on integrated
  Quality gate `PASS` for the exact assembled patch and its evidence. Missing,
  failed, errored, or unrun required checks cannot count as passing. A revised
  patch must pass the Quality gate before publication. Only confirmation of the
  requested revision allows `PR_IN_REVIEW`.
- Before routing feedback, check the reviewed revision against the confirmed
  PR head and determine intent and authority. Stale or competing feedback
  needs clarification unless it is known to be superseded. Answer-only
  feedback records `NO_CHANGE` without starting an iteration. An actionable
  change starts a linked iteration; reuse Preflight acceptance only for unchanged
  accepted inputs and approved scope. Scope changes require authorization
  before replanning. A comment alone does not confer it. Queue new feedback
  received during active rework and recheck the review context before routing.
- Apply transitions against the expected current record revision and stage
  inputs. Stale results may be retained for audit but cannot advance the
  active iteration or publish a patch.

### Idempotency and finite retries

**Proposed policy (CF-P11).** Agents own this policy and the work budgets.

- **Infrastructure retry:** Temporal, if adopted, automatically retries only
  retryable infrastructure or activity failures, such as a worker interruption.
  Retry the affected activity using its recorded inputs and logical key;
  restore the graph checkpoint and reconcile uncertain effects before
  dispatching more work. Use finite attempts, timeouts, and bounded backoff.
  A non-retryable failure or exhausted budget blocks progression.
- **Application-level outcomes:** Return `ABORTED`, `BLOCKED`, `REJECTED`, and
  verdicts from either gate as recorded outcomes, not retryable activity errors.
  Temporal never turns an application-level outcome into an automatic retry.
  An authorized `REVISE` consumes rework budget and produces a new plan or
  patch for the relevant gate; it does not rerun the same verdict. If
  revision cannot proceed, record a blocker.
- **Internal call retry:** LangGraph may retry individual retryable model or
  tool calls within bounded call and stage limits. Exhausting those limits
  does not make the resulting application-level outcome eligible for a Temporal retry.

Scope Factory keys to a Factory instance and external keys to the configured
provider/account/project destination (including repository for PRs and the
configured routing profile for inference). Keys identify logical operations,
not delivery attempts.

| Operation | Key within that scope |
| --- | --- |
| Ticket event ingestion | Dedupe upstream deliveries by configured source plus delivery ID when supplied. Dedupe the normalized event across polling and webhooks by ticket identity, affected subject, event kind, and exact source revision of that subject. Compare the normalized change for semantic replays, not delivery metadata. |
| Intake | Source item identity + `source_revision`. Maintain one parent `Task` per source item; a new source revision is not another task or an implicit restart. |
| Workspace, execution, or integration | Task + iteration + target work item or integration scope + operation + logical attempt ID. Retry the same request with the same key. Start a new logical attempt only after the prior outcome is known and a bounded retry or rework permits it. |
| Inference call | Exact `AgentWorkItem` reference (ID and revision) + purpose + logical call ID. Pin the original inputs, output contract, and routing/model configuration in the reservation. A replay returns the recorded response or reconciles the pending call; it does not blindly run inference again. |
| Gate evaluation | Task + iteration + gate and subject (plan, work item, or integration) + exact plan, patch and evidence references as applicable + gate policy version. Reuse the recorded final verdict for a replay of the same evaluation. |
| PR creation and update | Create: reserved Factory PR ID for the selected review surface. Update: external PR ID + target patch revision; pin the expected head in the request. No new PR ID just because creation timed out. |
| Feedback intake and routing | External PR ID + comment ID + comment revision. Record at most one route for that revision. Older deliveries cannot replace the latest known comment context. |

Reserve the key and persist the original input before dispatch. Concurrent
deliveries of the same input share the reservation; they do not independently
dispatch. A replay returns the recorded result or reconciles the pending
operation. The same key with different input is a conflict. After a timeout
or unknown write outcome, reconcile against the provider before resending.
If it cannot be resolved within budget, block rather than risk a duplicate.

Pin the retry policy version and positive, finite attempt limits for the
iteration (task-wide, per work item, integration, and publication), including the
first dispatch. Count dispatches before sending, including timed-out calls
and reconciliation calls, against the stage budget. Replaying a stored result
costs no attempt. Cap rework cycles across revised plans and patches.
Persist limits and usage for agent work, including model and tool calls,
stage attempts, and rework, in durable Factory state. Restore the remaining
budgets after a LangGraph or Temporal restart, replay, or resume. None of
those events, nor a revision within the same iteration, resets a budget.
Numerical limits and escalation authority are not selected.

### Block propagation and resume

- A blocker records the paused stage or operation, cause, evidence and
  upstream blocker references, remaining budgets, decision owner or missing
  input, and the checkpoint to resume. A work item blocker propagates to every
  transitive dependent. A blocked required work item puts the parent iteration in
  `BLOCKED` and prevents integration and publication. Independent work items may
  continue only under the same valid acceptance and when the blocker is not
  task-wide.
- Clear a root blocker only when its recorded condition has been met.
  Recompute dependencies and clear inherited blocks only after all their
  prerequisites are satisfied; preserve any independent blockers. Resume
  from the earliest invalidated stage. Changed plan inputs go back to
  planning and the Preflight gate, revised patches go back to the Quality gate,
  and uncertain publications are reconciled before any further write.
- Resume uses the remaining budget of the same iteration; duplicate events
  and restarts of LangGraph or Temporal do not refill it. If a required budget
  is exhausted, keep the iteration blocked and record the reason. An authorized
  successor iteration, if needed, links to that checkpoint and has an explicit
  new mandate and bounded policy. Resume never waives a gate verdict,
  required evidence, or human authorization.

## Comparison with DualPhaseCoding

Both sessions separate planning from execution and call for a check before work
advances. `DualPhaseCoding` is prior art, not a dependency or an inherited design.

| Concern | DualPhaseCoding | Code Factory |
| --- | --- | --- |
| Entry and gate | Interactive daytime planning, with human sign-off before a headless night phase. | Takes a `READY` task, plans by domain, and uses a Preflight gate. No day/night schedule or extra intake approval rule has been selected. |
| Work and execution | Dependency-ordered slices and a bounded Docker test-and-retry loop. | Specialized execution of accepted domain tasks, followed by a Quality gate. The proposal separates infrastructure retries from application-level rework; scheduling, isolation, and concrete limits remain open. |
| Handoff | Per-slice test contracts and execution metadata for the day-to-night handoff. | Needs traceability from the source task and accepted plan through validation and review feedback. No handoff format has been chosen. |
| Human review | Morning review of blocked slices; automated PR creation appeared as an exploration. | PR creation after the Quality gate passes and human comments returning for adjustment are core lifecycle steps. |

## Branch evidence from `work/resume-2026-12-24`

The public branch is inspiration only; it does not resolve or approve any local
decision. The branch head at review time was `9f9c378934f8b7e35309a98472e92902f8ca40ea`.
Its own README labels source behavior as dirty/unreleasable and explicitly
separates current source from live deployment or released-image claims.

- **Source-visible:** GitHub Actions OIDC issue intake, gateway-owned task state
  v2, resident LangGraph execution, bounded worker Jobs, and deterministic
  branch/PR publication after candidate validation. The branch does not merge
  pull requests.
- **Source-visible credential separation:** GitHub App installation tokens,
  OIDC-backed Actions submission, separate management identity, and
  supervisor-signed RS256 task capabilities. The task-capability private key
  belongs to the supervisor; the gateway holds only the public key.
- **Target/unknown:** provider-neutral `github-service` event adaptation and
  inbound PR-comment/review callbacks. The branch does not implement or infer
  the callback contract, and GitHub issue intake remains distinct from
  CodeHost publication.
- **Decision impact:** CF-P06 should build from the current GitHub Actions path
  without silently retiring or replacing it. CF-P12 must distinguish issue
  intake credentials from repository publication credentials. CF-P15 and
  CF-P17 must account for task capability, worker, and human-review boundaries.
  CF-P18 must distinguish gateway task state from provider facts and audit
  records. None of these branch observations changes the open status of any
  decision.

## Open decisions

See [Decisions.md](./Decisions.md#proposed-decisions) for status, confidence, and
questions to raise:

- **CF-P01 — Intake and decomposition:** Who sets `READY`, what must be
  present at intake, and how should ownership and dependencies across domains work?
- **CF-P02 — Gates and failure handling:** What does each gate accept and on
  what evidence? Who decides exceptions and when is work blocked or escalated?
- **CF-P03 — State and trace ownership:** Which system owns each status and
  what minimum evidence should it retain for a decision or revision?
- **CF-P04 — Review feedback and publication authority:** How are comments tied
  to reviewed revisions and routed or closed, and which human authority may
  approve wider scope? CF-P12 separately selects repository, PR-provider, and
  merge-policy rules.
- **CF-P05 — Modular contracts:** Are a coordinated plan and an integrated
  Quality gate the right boundaries, and which contract guarantees must
  replaceable providers demonstrate?
- **CF-P06 — Core modules and issue provider adapters:** Which GitHub issue
  scope, `READY` mapping, and event intake method should the first adapter use?
  What capabilities should subsequent adapters be required to supply?
- **CF-P07 — Module contracts and configuration:** How should provider adapter
  compatibility be declared, who may call `AgentWorkflow`, and what isolation
  is required if the modules share a runtime?
- **CF-P08 — Agent runtime and durable control plane:** Which cross-process
  recovery and human-wait guarantees would justify the
  [first-ranked stack](#kubernetes-first-infrastructure) over the alternatives?
- **CF-P09 — Human role boundaries:** Developer / Project Manager controls Issue
  and PR, while the Platform Administrator manages Modules and Cluster. What
  authorization model should grant, audit, and enforce these boundaries?
- **CF-P10 — Management Portal:** Which Code Factory API operations, status
  projections, and telemetry should the independent portal expose, and how
  should it present blocker clearance and authorized resume?
- **CF-P11 — Retry, rework, and durable budgets:** Which errors qualify as
  retryable infrastructure or activity failures, what limits and backoff apply,
  and what evidence and authority are required to resume blocked work?

Concrete serializers, storage engines, model backends, execution runtimes, and
numeric limits are [deferred implementation details](./Decisions.md#deferred-implementation-details),
not approved design choices.

## Missing decisions before implementation

All entries are **OPEN / NOT RESOLVED / NOT IMPLEMENTED**. Defaults are
recommendations only; numeric limits and targets remain open.

Numbering is canonical in [Decisions.md](./Decisions.md#decision-lifecycle-and-review-baseline):
repository/PR policy is **CF-P12**, not `CF-D05`; CF-P04 is limited to feedback
routing and publication authority. The later proposals are CF-P13 through
CF-P22. The prior `CF-D05` classification is removed and the one-position
numbering offset is corrected.

| Proposal | Planning scope | Decision to make |
| --- | --- | --- |
| [CF-P12](./Decisions.md#cf-p12-repository-pr-provider-and-merge-policy) | MVP | Bind the target repository and PR provider independently of intake; set publication, concurrency, human merge, and closure rules. |
| [CF-P13](./Decisions.md#cf-p13-ready-authority-and-criteria) | MVP | Define `READY` authority, intake evidence and snapshots, and invalidation when eligibility changes. |
| [CF-P14](./Decisions.md#cf-p14-task-and-domain-ownership) | MVP | Assign parent, domain, dependency, and contract owners; decide who handles conflicts and review dispositions. |
| [CF-P15](./Decisions.md#cf-p15-gate-contracts) | MVP | Specify revision-bound gate inputs, independent evaluators, evidence, verdicts, failures, and exceptions. |
| [CF-P16](./Decisions.md#cf-p16-model-gateway) | MVP | Select inference capabilities, routing, credential and data controls, and failure semantics without granting gate authority. |
| [CF-P17](./Decisions.md#cf-p17-execution-sandbox-and-security) | MVP | Set workspace, process, identity, and egress isolation, provenance, cleanup, and incident handling. |
| [CF-P18](./Decisions.md#cf-p18-evidence-and-audit-retention) | Production | Assign evidence and audit ownership; define integrity, access, retention, deletion, and export. |
| [CF-P19](./Decisions.md#cf-p19-kubernetes-and-runtime-topology) | Production | Choose Kubernetes workload, transport, state and recovery boundaries, and when to adopt Temporal. |
| [CF-P20](./Decisions.md#cf-p20-management-portal-authorization) | Production | Define role and object scope, read versus control access, sessions, privileged operations, and audit. |
| [CF-P21](./Decisions.md#cf-p21-observability-and-service-level-objectives) | Production | Define correlated signals, alert and incident ownership, and service-level objectives. |
| [CF-P22](./Decisions.md#cf-p22-tenancy-cost-and-quotas) | Initial boundary; broader policy deferred | Choose initial tenant isolation and guardrails; defer broader cost, fairness, billing, and quota policy. |

Deferral applies to broader policy, not to choosing the initial isolation
boundary. It does not mean approved or rejected.
