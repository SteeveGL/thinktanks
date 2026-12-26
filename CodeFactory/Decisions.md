# Decisions — Code Factory

This log separates the user-supplied workflow concepts from design proposals.
The current user's explicit direction is that **nothing is resolved yet and all
decisions remain open**. Request `code-factory-doc-write-20261226-0837`
authorizes these session documents only; it does not approve a design or
authorize implementation of Code Factory.
[Summary.md](./Summary.md) is the authoritative session record.
**Implementation status: NOT IMPLEMENTED.**

## Decision lifecycle and review baseline

- **Status:** Every `CF-D` and `CF-P` entry is **OPEN / NOT RESOLVED / NOT
  IMPLEMENTED**. `D` identifies a workflow concept explicitly supplied by the
  user; `P` identifies an unapproved design proposal. Neither prefix means
  accepted.
- **Authority:** The user is the documented authority for the provenance of the
  four `CF-D` concepts and for the instruction that all entries remain open.
  Final decision and approval authority, approvers, and approval evidence are
  **TBD** for every entry.
- **Confidence:** 🟢 on a `CF-D` entry means only that the concept is explicit
  in the supplied brief. It is not validation or approval. 🟡 on a `CF-P` entry
  means the proposal is untested.
- **Defaults:** Recommended defaults, alternatives, risks, and validation
  criteria are discussion inputs. No default may be treated as implementation
  authority or a compatibility promise.
- **Dependencies:** Links below identify design dependencies, not decisions
  accepted transitively. A dependent entry remains open even if a related
  default is later reviewed.
- **Numbering:** Repository/PR policy is `CF-P12`, not `CF-D05`. The former
  `CF-D05` material is therefore a proposal, and the former `CF-P12` onward
  sequence advances by one. CF-P04 remains limited to feedback routing and
  publication authority; CF-P12 supplies the provider and merge-policy detail.
- **Branch evidence:** The public
  [`work/resume-2026-12-24`](https://github.com/UtopikPrompt/codefactory/tree/work/resume-2026-12-24)
  branch at review head `9f9c378934f8b7e35309a98472e92902f8ca40ea` demonstrates
  a source-verified GitHub Actions issue-intake path and task-capability flow,
  but the branch labels that source dirty/unreleasable and leaves the
  provider-neutral event adapter and PR callbacks target/unknown. This evidence
  informs defaults and risks; it does not resolve a `CF-D` or `CF-P` entry.

## Open supplied-concept decisions

### CF-D01: Intake and decomposition

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟢 Explicit in
the user-supplied concept.

- **Supplied concept:** A `READY` task enters Code Factory; the workflow
  orchestrator decomposes it by domain, and specialized agents plan the work.
- **Open boundary and alternatives:** Intake may use one coordinated plan or
  independently accepted domain plans with an explicit consistency check. The
  concept does not choose `READY` criteria, domain taxonomy, decomposition
  ownership, scheduling, or acceptance granularity.
- **Dependencies:** CF-P01, CF-P13, CF-P14, and CF-P15 define intake, ownership,
  domain ownership, and gate detail. Final consistency also depends on CF-P12
  for the target destination.
- **Validation next:** Walk a cross-domain `READY` task through missing or
  revoked eligibility, changed source snapshots, dependency conflicts, and
  coordinated versus independent planning.

### CF-D02: Preflight before execution

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟢 Explicit in
the user-supplied concept.

- **Supplied concept:** The Preflight gate reviews planned work before agents
  execute it; only matching accepted work may enter execution.
- **Open boundary and alternatives:** Preflight could accept a coordinated plan
  or separately bounded work items with a later integration check. The concept
  does not choose evaluator independence, acceptance criteria, failure
  semantics, exception authority, or whether re-evaluation applies per policy.
- **Dependencies:** CF-P02, CF-P11, CF-P14, CF-P15, CF-P17, and CF-P18
  determine gate flow, budgets, ownership, contracts, sandbox boundaries,
  and evidence retention.
- **Validation next:** Exercise accepted, revised, blocked, stale, missing, and
  failed plan evaluations, plus a post-acceptance change to a source or target.

### CF-D03: Quality before publication

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟢 Explicit in
the user-supplied concept.

- **Supplied concept:** A Quality gate validates executed work before Code
  Factory publishes a PR in a project-management system.
- **Open boundary and alternatives:** Quality may evaluate work items before
  integration, the integrated patch only, or both. The concept does not choose
  evidence, evaluator, risk classes, provider, publication authority, or merge
  policy; it does not authorize human approval.
- **Dependencies:** CF-P02, CF-P04, CF-P12, CF-P15, CF-P17, and CF-P18 cover
  gate flow, feedback, repository policy, gate contracts, security, and
  evidence.
- **Validation next:** Validate work-item and integration evidence, exact input
  and patch revision binding, incomplete checks, publication failure, and a
  patch changed after validation.

### CF-D04: Human feedback returns for adjustment

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟢 Explicit in
the user-supplied concept.

- **Supplied concept:** Human PR comments return to Code Factory for
  adjustment.
- **Open boundary and alternatives:** Feedback may be human-triaged, routed by
  policy, answered without code, handled as in-scope rework, or escalated as a
  new scope request. A comment does not itself grant edit, publication, merge,
  thread-resolution, or scope authority.
- **Dependencies:** CF-P04, CF-P12, CF-P14, CF-P15, and CF-P20 determine
  routing, PR policy, ownership, gates, and portal/evidence access.
- **Validation next:** Exercise stale, competing, answer-only, malicious,
  scope-changing, and post-closure comments, including concurrent publication
  and review revisions.

## Proposed decisions

These entries are proposals only. Each recommended default is a starting point
for validation, not a selected implementation.

### CF-P01: Intake and domain planning

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟡 Untested.

- **Context:** A `READY` task enters the Factory and is decomposed by domain
  before specialist planning and execution.
- **Constraint:** `READY` intake, Preflight acceptance, and execution remain
  separate. Ownership and dependency decisions must not grant workflow or gate
  authority.
- **Recommended default:** Require one coordinated plan that identifies domain
  ownership, shared interfaces, dependencies, acceptance criteria, and the
  source and target revisions. Name a parent owner for conflicts and preserve
  the exact source snapshot used for intake.
- **Alternatives:** Accept independent domain plans only when an integration
  check confirms consistency; or require all planning under one accountable
  owner for repositories with limited domain boundaries.
- **Risks:** A loose `READY` definition can admit stale or unauthorized work;
  missing ownership or dependency visibility can cause duplicate work,
  blocked handoffs, or integration conflicts.
- **Dependencies:** CF-D01 supplies the concept boundary; CF-P07, CF-P13,
  CF-P14, and CF-P15 add provider configuration, READY ownership, task
  ownership, and gate readiness criteria.
- **Validation next:** Test authorized and revoked `READY` transitions, missing
  plan inputs, cross-domain dependencies, ownership conflicts, and changed
  source snapshots. Decide the eligible setter roles and minimum intake fields.

### CF-P02: Revision-bound gates and failure handling

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟡 Untested.

- **Context:** Preflight reviews planned work before execution, while Quality
  reviews the resulting patch before PR publication.
- **Constraint:** Verdicts must bind to exact immutable inputs, and gate
  evaluators must remain distinct from executors. A gate failure is not
  automatically an infrastructure retry.
- **Recommended default:** Evaluate the coordinated plan revision in Preflight
  and the exact patch, plan, and evidence in Quality. Route application-level
  `REVISE` outcomes to authorized, budgeted rework and `BLOCK` outcomes to a
  recorded blocker with no automatic retry.
- **Alternatives:** Accept independent tasks before aggregate integration
  checks, or use one evaluator service for both gates with separate policies
  and identities. Human review may supplement qualitative checks.
- **Risks:** Stale verdict reuse, weak evaluator independence, missing evidence,
  or ambiguous exception authority can permit work to advance without valid
  authorization or validation.
- **Dependencies:** CF-D02 and CF-P11 define the gate boundary and retry
  separation; CF-P15, CF-P18, and CF-P19 define verdict contracts, retention,
  security, and runtime topology.
- **Validation next:** Exercise plan and patch revisions, missing and failed
  checks, evaluator errors, policy changes, rework limits, and exception
  requests. Decide evaluator granularity and evidence per risk class.

### CF-P03: State and trace ownership

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟡 Untested.

- **Context:** The parent task, domain work, gate verdicts, patches, PRs, and
  review comments form a multi-iteration evidence chain.
- **Constraint:** References must distinguish provider revisions from Factory
  record revisions and must not copy sensitive source or log payloads without
  a retention need.
- **Recommended default:** Let Agents own Factory state and link revisions to the
  source, plan, verdicts, execution evidence, patch, PR, and comments. Keep the
  provider systems authoritative for issue and PR facts.
- **Alternatives:** Store projections and evidence metadata in a single
  transactional system, or separate workflow state from an append-only audit
  and evidence store.
- **Risks:** Split ownership without durable references can lose causality,
  permit conflicting status updates, or make a mutable external record appear
  to justify a historical decision.
- **Dependencies:** CF-P05 supplies record contracts; CF-P12, CF-P18, and
  CF-P22 define provider facts, evidence retention, and tenant scope.
- **Validation next:** Walk one task through replanning, review rework, and a
  changed source snapshot. Decide authoritative writers, record retention, and
  the minimum revision and integrity fields.

### CF-P04: Review feedback and publication authority

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟡 Untested.

- **Context:** Human PR comments return to Code Factory and may request a
  code adjustment, clarification, or new scope.
- **Constraint:** A comment does not confer scope, publication, merge, or
  thread-resolution authority. Every revised patch must be validated before
  publication.
- **Recommended default:** Triage each comment against its reviewed revision and
  authority. Reuse accepted scope only for covered adjustments; route scope
  changes to authorized replanning. Publish only a matching Quality-validated
  patch and link the resulting revision to the disposition.
- **Alternatives:** Update the same open PR for bounded rework, or create a
  follow-up PR for material scope or after closure. A human triage step can
  precede automated routing where intent is ambiguous.
- **Risks:** Stale or competing comments can trigger conflicting edits; broad
  interpretation of feedback can expand scope; uncertain publication can
  duplicate or overwrite a revision.
- **Dependencies:** CF-D04 supplies the feedback boundary; CF-P12, CF-P14,
  CF-P15, and CF-P20 define PR policy, review disposition ownership, gates,
  and portal access. This entry deliberately does not select a repository
  provider or merge policy.
- **Validation next:** Exercise stale, competing, answer-only, and
  scope-changing comments, concurrent publication, PR closure, and review
  thread resolution. Decide the provider boundary and human authorities.

### CF-P05: Modular contracts and replaceability

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟡 Untested.

- **Context:** The proposed architecture uses
  [modular contracts](./Summary.md#proposed-modular-architecture-schema) to
  isolate intake, agents, models, and provider-specific behavior.
- **Constraint:** Replaceability must preserve identity, revision, authority,
  failure, idempotency, and evidence semantics; normalized data alone is not a
  sufficient contract.
- **Recommended default:** Use versioned records, public logical APIs,
  replaceable adapters, revision-bound gates, and bounded resumable execution.
  Treat the coordinated plan and integrated Quality result as stable
  integration boundaries.
- **Alternatives:** Use finer-grained public boundaries or collapse modules for
  an MVP deployment while retaining distinct API and permission contracts.
- **Risks:** Provider-specific behavior can leak into Agents, adapter
  replacement can change retry safety, or shared deployment can erase intended
  trust and configuration boundaries.
- **Dependencies:** CF-P03, CF-P07, CF-P12, CF-P16, and CF-P19 define state,
  APIs, provider boundaries, inference contracts, and runtime topology.
- **Validation next:** Run contract tests against representative adapters and
  version changes. Decide required compatibility, unknown enum, reconciliation,
  and authority guarantees.

### CF-P06: Core modules and issue provider adapters

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟡 Untested.

- **Context:** The [Issue Gateway, Agents, and Model Gateway](./Summary.md#core-modules)
  separate source intake, orchestration, and inference. GitHub Issues is the
  proposed first issue adapter.
- **Constraint:** Ticket intake credentials and provider behavior must not
  confer workspace or PR publication permissions. Future adapters must
  preserve the canonical contract.
- **Recommended default:** Keep the three core modules distinct, register
  versioned issue adapters, and evaluate GitHub Issues first with explicit
  repository scope, a configured `READY` mapping, exact snapshot reads, and
  polling or verified webhook delivery.
- **Alternatives:** Use another first provider or begin with a single embedded
  adapter behind the Issue Gateway contract; later extraction must preserve
  the same identity and revision semantics.
- **Risks:** An ambiguous mapping can start unauthorized work, delivery
  deduplication can fail across adapter paths, or shared credentials can
  expand privileges beyond intake.
- **Dependencies:** CF-P05, CF-P07, CF-P12, CF-P13, and CF-P17 determine the
  adapter contracts, configuration, repository separation, `READY` evidence,
  and sandbox boundaries.
- **Validation next:** Exercise duplicate events, missing historical revisions,
  source moves, and independent PR destinations. Decide GitHub scope, mapping,
  delivery mode, and mandatory future-adapter capabilities.

### CF-P07: Module APIs and configuration boundaries

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟡 Untested.

- **Context:** Core module APIs and the
  [provider adapter registry](./Summary.md#provider-adapter-registry) define
  how callers, sources, and adapters connect.
- **Constraint:** A public logical API need not be a network endpoint, but every
  caller and deployment boundary still requires authentication,
  authorization, schema compatibility, and bounded configuration access.
- **Recommended default:** Publish versioned module contracts and bind each
  source to a compatible adapter registration. Expose only authorized
  orchestration reads and commands through `AgentWorkflow`; keep credentials,
  routing, and gate configuration with their owning modules.
- **Alternatives:** Deploy modules separately for stronger trust boundaries, or
  co-locate them with process-level identity and permission enforcement.
- **Risks:** Shared runtime assumptions can bypass module controls; a loosely
  declared adapter version can cause silent translation errors or unsupported
  behavior.
- **Dependencies:** CF-P05 and CF-P06 define contract and provider boundaries;
  CF-P10, CF-P16, CF-P19, and CF-P20 constrain portal, model, runtime, and
  authorization access.
- **Validation next:** Test incompatible registrations, duplicate bindings,
  unauthorized callers, cross-module credential access, and shared-runtime
  isolation. Decide API callers and compatibility declarations.

### CF-P08: Agent runtime and durable control plane

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟡 Untested.

- **Context:** Kubernetes is the first target. The proposed stack ranking is
  LangGraph + Temporal, LangGraph + Dapr Workflow, then LangGraph + Jobs and
  checkpoints; Azure Durable Functions is not a Kubernetes-first
  recommendation.
- **Constraint:** LangGraph remains the agent and graph runtime. Temporal, if
  selected, is an optional control plane and cannot execute graph nodes,
  route agents, or issue Factory decisions.
- **Recommended default:** Keep graph-level runtime in Agents, evaluate Temporal
  first for demonstrated needs such as durable scheduling, timers, process
  recovery, or human waits, and dispatch only bounded LangGraph activities
  through it.
- **Alternatives:** Use Dapr Workflow when it is already operated, or use
  Kubernetes Jobs and PostgreSQL checkpoints while implementing durable
  coordination in Agents.
- **Risks:** Adopting a control plane without a demonstrated need adds
  operational complexity; omitting one can leave waits, budgets, or uncertain
  operations unrecoverable after process loss.
- **Dependencies:** CF-P05, CF-P11, and CF-P19 define replaceability, finite
  retries, and deployment boundaries; CF-P21 supplies recovery signals and
  objectives.
- **Validation next:** Define required recovery and wait scenarios, run
  interruption and restore walkthroughs, and compare operating costs. Decide
  which guarantees justify Temporal.

### CF-P09: Human role boundaries

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟡 Untested.

- **Context:** The proposed [roles](./Summary.md#roles) separate
  Developer / Project Manager control of issue and PR decisions from Platform
  Administrator control of modules and cluster operations.
- **Constraint:** Role names do not imply access by default. Internal plans,
  gates, retries, inference routing, and source or PR authority require
  explicit, enforceable permissions and audit evidence.
- **Recommended default:** Use default-deny identities mapped to the two role
  boundaries, with scoped delegation and separately recorded human approvals.
  Enforce controls in each API or provider integration rather than in a UI.
- **Alternatives:** Split the broad roles into repository, evidence, security,
  and operations roles, or add a temporary two-person approval model for
  sensitive control actions.
- **Risks:** Broad group mappings can cross issue, execution, model, or
  publication trust boundaries; missing revocation and audit trails can make
  accountability unverifiable.
- **Dependencies:** CF-P07, CF-P12, CF-P14, CF-P17, and CF-P20 define exposed
  operations, PR authority, decision ownership, sandbox grants, and portal
  authorization.
- **Validation next:** Test positive and negative access for each action and
  object, delegation, revocation, and emergency access. Decide identity,
  permission, audit, and enforcement points.

### CF-P10: Management Portal boundary

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟡 Untested.

- **Context:** The independent [Management Portal](./Summary.md#management-portal)
  displays Factory state and offers authorized operational controls through
  Code Factory APIs.
- **Constraint:** The portal must not expose a durable-engine console or replace
  Agents, gate decisions, issue authority, or PR review authority.
- **Recommended default:** Serve projected task, gate, evidence, retry, and
  blocker status through scoped APIs. Offer Platform Administrator controls
  as explicit authorized requests, with expected state and blocker checks on
  every mutation.
- **Alternatives:** Start read-only and add controls after access policies are
  proven, or use separate views for operations and evidence review to reduce
  privilege aggregation.
- **Risks:** Stale projections can prompt incorrect resume actions; UI-only
  checks can be bypassed; sensitive evidence links can expose restricted data.
- **Dependencies:** CF-P03, CF-P07, CF-P09, CF-P11, CF-P18, and CF-P20 define
  trace data, APIs, roles, resume budgets, retention, and portal authorization.
- **Validation next:** Walk blocked and retry scenarios through the API,
  including stale state, unauthorized actions, and resume conditions. Decide
  operations, telemetry sources, refresh behavior, and evidence permissions.

### CF-P11: Retry, rework, and durable budgets

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟡 Untested.

- **Context:** LangGraph and a possible durable control plane may recover
  interrupted activities, while application outcomes and gate verdicts require
  explicit workflow routing.
- **Constraint:** Infrastructure retries must not convert `ABORTED`, `BLOCKED`,
  `REJECTED`, or gate verdicts into automatic retries. Budgets survive replay,
  restart, revision, and resume.
- **Recommended default:** Retry only classified retryable infrastructure or
  activity failures with reconciled idempotency keys, finite attempts, bounded
  backoff, and persistent budgets. Route `REVISE` to authorized rework and
  unresolved failures to a blocker.
- **Alternatives:** Use no cross-process control-plane retries for an MVP and
  recover only from recorded checkpoints, or add provider-specific retry
  classes where their reconciliation guarantees are proven.
- **Risks:** Blind replay can duplicate effects or spend; permissive retry
  classification can loop on application failures; resetting budgets can
  conceal unbounded work.
- **Dependencies:** CF-P02, CF-P08, CF-P12, CF-P14, CF-P19, and CF-P22 define
  gate failures, runtime recovery, external effects, resume ownership,
  deployment durability, and quotas.
- **Validation next:** Simulate timeouts with known and unknown outcomes,
  worker loss, exhausted attempts, rework, and blocked resume. Decide retryable
  errors, limits, backoff, escalation, and required resume evidence.

The [pre-implementation decision index](./Summary.md#missing-decisions-before-implementation)
groups the proposals below. Defaults are starting points for discussion.
Acceptance criteria are proposed expected outcomes, not observed results.

### CF-P12: Repository, PR provider, and merge policy

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟡 Untested.

- **Context:** CF-D03 requires validated work before publication, while
  CF-P04 governs review-feedback routing. Neither selects the target
  repository, PR provider, publishing identity, concurrency behavior, or
  merge and closure policy.
- **Risks:** Treating the issue provider as the repository provider, using
  broad publication credentials, overwriting a concurrent PR head, or
  conflating publication with approval, merge, or closure can corrupt
  state or exceed authority.
- **Constraint:** Issue and repository bindings are separately authorized.
  The publisher cannot acquire gate, merge, closure, review-thread, or scope
  authority by holding repository credentials. Provider facts must be
  confirmed rather than inferred from a timeout or local request.
- **Recommended default:** Evaluate GitHub first as the repository/PR
  provider without coupling that choice to the issue adapter. Pin the target
  repository and review surface for a Factory run, and reject retargeting
  without a newly authorized run. Use a dedicated least-privilege publishing
  identity with no merge, close, or thread-resolution permission. Update the
  same open PR for bounded in-scope rework; create a follow-up PR for a
  significant scope or review-history change. Block on stale or conflicting
  heads, uncertain writes, and unsupported provider semantics. Keep
  publication, human approval, merge, and closure as distinct states; humans
  retain merge and review authority.
- **Alternatives:** Select another compatible repository/PR provider, support
  multiple publication adapters from the start, or require a follow-up PR for
  every iteration. A provider may be excluded if it cannot confirm immutable
  revisions, expected-head updates, or uncertain-write reconciliation.
- **Dependencies:** CF-P04, CF-P06, CF-P07, CF-P09, CF-P11, and CF-P15 define
  review routing, adapter separation, configuration, identities, retry keys,
  and gate evidence. This proposal does not select the issue provider.
- **Validation next:** Decide the concrete target repository and provider,
  branch protections, required reviewers, merge method, publishing identity,
  follow-up criteria, closure behavior, retention of review history, and
  human/thread-resolution authorities. Test create and update timeouts,
  duplicate delivery, concurrent heads, closure during rework, and a
  separately bound issue provider.

### CF-P13: READY authority and criteria

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟡 Untested.

- **Context:** [`READY`](./Summary.md#lifecycle) is the upstream condition for
  intake, not Preflight acceptance or permission to execute.
- **Risks:** A status value without actor and revision evidence can
  start unauthorized work or make a stale request look current.
- **Constraint:** Define who can set and revoke eligibility, what
  snapshot and proof the Issue Gateway requires, and how Agents reconcile
  changed, revoked, or superseded eligibility before and after intake. This
  does not change Preflight or authorize status writes back to the issue.
- **Recommended default:** Map a protected upstream status to `READY` only
  when it was set by an authorized project role. Before intake, confirm the
  current status and pin the exact `Ticket` revision, setter identity, and
  transition evidence. Require a stated outcome, scope, verifiable acceptance
  criteria, known constraints and dependencies, and an unambiguous target
  binding. A revocation or material change after intake holds further dispatch
  and publication pending reconciliation; adopting a new source revision
  requires a revised plan and new Preflight. Preserve the prior record and do
  not reset budgets or retract an already published PR implicitly.
- **Alternatives:** Map a label if provider history can prove an
  authorized setter for the relevant revision, or require a separate recorded
  intake approval linked to a snapshot if the provider cannot protect the
  transition. The latter adds an approval handoff.
- **Dependencies:** CF-D01 and CF-P01 supply the intake concept and planning
  boundary; CF-P06, CF-P07, CF-P09, CF-P14, and CF-P15 supply issue adapters,
  configuration, role authority, task ownership, and gate inputs.
- **Validation next:** Decide setter and revoker roles, attribution evidence
  per adapter, eligibility expiry, and which edits may be recorded without
  replacing the pinned snapshot. Validate that unauthorized setters, missing
  snapshots, revoked status, and duplicate or delayed events cannot start
  planning or restore eligibility. Superseding the pinned source must hold work
  until authorized reconciliation and a new Preflight.

### CF-P14: Task and domain ownership

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟡 Untested.

- **Context:** [Domain specialists](./Summary.md#component-boundaries) can plan
  and execute distinct work items, but dependencies, shared contracts, and
  review comments can span several domains.
- **Risks:** Unowned work and conflicting interface changes can stall
  integration or silently widen what was accepted.
- **Constraint:** Assign accountability for parent scope and review
  disposition, domain work, shared contracts, dependency handoffs, delegation,
  and escalation. Owners do not replace the orchestrator, Preflight or Quality
  verdicts, or acquire publication or merge rights through ownership.
- **Recommended default:** Name one accountable human parent owner and one
  owner per domain work item and shared contract in the plan. Record producer
  and consumer owners and the versioned output each dependency expects. Allow
  scoped delegation with a named delegate and retained accountability. Route
  actionable feedback to the configured domain owner; refer scope changes and
  unresolved cross-domain disputes to the parent owner for a scope decision.
  Block affected work and dependents until the decision is recorded and route
  changed plan inputs back through Preflight.
- **Alternatives:** A central owner can cover all work in a small
  repository but can become a bottleneck. A domain council can decide shared
  contract disputes, but needs a named tie-breaker and escalation path.
- **Dependencies:** CF-P01, CF-P04, CF-P09, CF-P13, and CF-P15 define
  decomposition, review routing, role permissions, READY authority, and gate
  acceptance. Ownership does not replace any of those authorities.
- **Validation next:** Decide the domain taxonomy, assignment and backup
  rules, delegation limits, and escalation authority. Validate that missing
  owners or mandatory dependencies prevent acceptance, a disputed shared
  contract blocks affected consumers without redirecting unrelated work, and
  every review disposition records actor, rationale, and outcome.

### CF-P15: Gate contracts

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟡 Untested.

- **Context:** [Preflight and Quality](./Summary.md#state-enums-and-transition-invariants)
  answer different questions: whether planned work may run, and whether
  executed work satisfies the accepted criteria.
- **Risks:** Reusing stale verdicts or letting executors certify their
  own work breaks the link between authorization, evidence, and progression.
- **Constraint:** Define gate inputs, evaluation granularity, evaluator
  authority and isolation, evidence requirements, verdict schema, policy
  ownership and versioning, failures, exceptions, and re-evaluation triggers.
  Gates neither edit the repository nor publish, merge, or advance state.
- **Recommended default:** Use a separate evaluator identity, read-only with
  respect to the submitted inputs, with no executor or publisher privileges.
  Preflight (`ACCEPT`, `REVISE`, `BLOCK`) checks the exact coordinated plan,
  including source and base revisions, owners, allowed scope, dependency graph,
  and criteria. Quality (`PASS`, `REVISE`, `BLOCK`) checks the matching accepted
  plan, input pins, exact patch, and criterion evidence at work-item scope and
  again on the integrated patch. Record the evaluator, applicable provider/model
  version, policy version, scope, exact input references, rationale, and
  findings in each `GateVerdict`. Require actual results for every required
  check. Route exceptions to a named independent policy owner; any approved
  policy change is versioned and requires evaluation, not a manual `PASS`.
- **Alternatives:** Per-item Preflight allows separate approval of
  independent tasks but needs a shared-plan consistency check. Integrated-only
  Quality simplifies evaluation but detects dependency faults later. Use human
  review or model-assisted findings for qualitative criteria; the evaluator
  remains accountable for the verdict in either case.
- **Dependencies:** CF-D02, CF-D03, CF-P02, CF-P09, CF-P14, CF-P16, and
  CF-P18 define the gate purposes, failure flow, identities, ownership,
  inference isolation, and retained evidence.
- **Validation next:** Decide mandatory checks by risk class, independent
  human-review triggers, policy change authority, and verdict invalidation on
  policy updates. Validate that changed plans, patches, evidence, pins, or
  applicable policy require new evaluation; incomplete or errored checks
  cannot yield `PASS`; and timeouts, `REVISE`, and `BLOCK` cannot advance or
  retry automatically.

### CF-P16: Model Gateway

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟡 Untested.

- **Context:** The [Model Gateway](./Summary.md#core-modules) translates
  inference across configured backends; Agents consume the result.
- **Risks:** Silent fallback changes reproducibility, cost, and data
  exposure. A timeout can still have consumed provider capacity or budget.
- **Constraint:** Define MVP inference capabilities, backend adapter
  semantics, versioned routing and failure policies, credential and data
  handling, telemetry, and limits. Model results do not authorize actions,
  issue gate verdicts, or publish changes.
- **Recommended default:** Support non-streaming text inference with validated
  structured output when requested, with one approved backend/model per
  versioned routing profile. Pin the configuration in `infer(request, key)`.
  Keep backend credentials inside the gateway, restrict input by the profile's
  data classification and destination policy, and omit prompt/response bodies
  from default telemetry. Correlate the resolved backend/model, latency,
  outcome, and usage when known. Normalize transient failure, throttling,
  denial, invalid output, and unknown outcome. Reconcile unknown calls before
  redispatch and do not silently switch routes on replay.
- **Alternatives:** Self-hosting can keep more data in the deployment
  boundary but adds operations work. Explicit fallback can improve availability
  but needs permitted data egress, a new recorded routing decision, and a
  separate budget check rather than rewriting the original request.
- **Dependencies:** CF-P05, CF-P07, CF-P09, CF-P15, CF-P17, CF-P19, and
  CF-P22 define replaceable contracts, configuration, permissions, gate
  isolation, execution security, runtime identity, and usage limits.
- **Validation next:** Decide the first backend and models, data retention and
  residency, profile approval and fallback, modalities, availability goals, and
  call limits. Validate that unapproved profiles or destinations are denied,
  completed calls replay the recorded result, timeouts and malformed output are
  not treated as success, and redacted telemetry exposes neither credentials
  nor workflow authority.

### CF-P17: Execution sandbox and security

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟡 Untested.

- **Context:** Execution handles repository content, tools, and dependencies in
  a [scoped workspace](./Summary.md#replaceable-interfaces). None of those
  inputs grants authority beyond the accepted work.
- **Risks:** A change or dependency can perform unintended actions if
  the worker inherits host, network, or publication privileges.
- **Constraint:** Define isolation per execution class: workspace,
  process, filesystem, network and egress, identity, secret and tool grants,
  dependency and artifact provenance, limits, cleanup, and incident handling.
  This does not grant repository publication or gate authority.
- **Recommended default:** Run each accepted attempt in an ephemeral,
  non-privileged, non-root sandbox without host mounts or sockets. Pin the
  base, input artifacts, and approved tool image; give the worker only an
  attempt-scoped identity and writable workspace. Deny network egress by
  default and grant only policy-approved destinations and tools needed by the
  execution class. Keep issue, model backend, and PR credentials out of the
  sandbox. Record dependency and output provenance and verify output scope
  before handoff. Release the workspace and expire grants on terminal outcomes;
  quarantine suspect outputs and notify the security owner on a violation.
- **Alternatives:** A sandboxed container runtime or microVM can
  strengthen isolation for higher-risk work but costs more to operate. A
  persistent worker can improve cache reuse but needs a verified cleanup and
  isolation design; it is not the default for untrusted inputs.
- **Dependencies:** CF-P01, CF-P07, CF-P09, CF-P12, CF-P14, CF-P15, and
  CF-P19 define accepted scope, configuration, identities, publication
  separation, work ownership, gate evidence, and topology.
- **Validation next:** Decide execution risk classes, runtime and tool policy,
  dependency mirrors, credential brokerage, incident ownership, and resource
  limits. Validate that out-of-scope writes are not exported, prohibited
  host, network, and credential access is denied, patches identify exact
  inputs, and violations quarantine output while termination removes access
  and the workspace without deleting authorized evidence.

### CF-P18: Evidence and audit retention

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟡 Untested.

- **Context:** [Traceability](./Summary.md#traceability) spans Factory decisions,
  execution evidence, and issue and PR systems that own upstream facts.
- **Risks:** Reviewers may be unable to reconstruct what happened without
  relying on mutable logs or keeping sensitive payloads indefinitely.
- **Constraint:** Assign authoritative records and owners, integrity and
  access controls, retention and deletion classes, redaction, export and
  discovery, and legal hold handling. This does not set telemetry retention
  or transfer ownership of source issues or PRs to the Factory.
- **Recommended default:** Use an append-only Factory decision and audit
  ledger while records are retained, with exact revision and digest references
  to access-controlled evidence storage. The issue and PR providers own
  upstream facts; retain the permitted snapshots needed to prove what the
  Factory used. Have the workflow owner maintain evidence linkage and a
  designated audit custodian control access and export. Separate verdict and
  authorization records from shorter-lived diagnostic payloads. Redact at
  capture, record approved accesses, exports, and deletions, and retain a
  permitted deletion marker that explains an unavailable reference.
- **Alternatives:** A single transactional store simplifies reference
  consistency at small scale but mixes evidence access and lifecycle needs.
  Write-once storage adds tamper resistance for selected record classes but
  must account for deletion obligations and holds.
- **Dependencies:** CF-P03, CF-P09, CF-P12, CF-P15, CF-P20, CF-P21, and
  CF-P22 define trace ownership, permissions, PR facts, evidence contracts,
  portal access, telemetry separation, and tenant scope.
- **Validation next:** Decide stores and integrity attestation, custodian and
  reviewer permissions, data classification, residency, retention periods,
  hold and deletion authority, and export formats. Validate end-to-end trace
  from a retained PR revision, rejection on digest mismatch, denial of
  unauthorized reads and exports, and deletion that respects holds and records
  no sensitive payload.

### CF-P19: Kubernetes and runtime topology

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟡 Untested.

- **Context:** The [Kubernetes stack ranking](./Summary.md#kubernetes-first-infrastructure)
  prefers evaluating Temporal first when durability needs justify it.
  LangGraph is the proposed agent runtime either way.
- **Risks:** Checkpoint recovery alone does not prove that provider
  writes can safely be replayed or that budgets survive a worker interruption.
- **Constraint:** Choose Kubernetes workload and trust boundaries,
  transport, checkpoint and authoritative state ownership, lifecycle,
  availability, recovery, rollout, and operator responsibilities, including
  the conditions for adopting a durable control plane. Do not create a fourth
  core module or move gate authority into infrastructure.
- **Recommended default:** Evaluate a Kubernetes baseline with a trusted
  `AgentWorkflow` service, isolated Jobs for execution attempts, separate
  identities for gate, model, and publication operations, and authenticated
  internal API calls. Use PostgreSQL for LangGraph checkpoints and separately
  scoped Agents-owned state for task transitions, operation reservations, and
  budgets. Persist review waits as Factory state, not waiting worker processes.
  Have the platform operator own backups, restoration, and compatible rollouts.
  Evaluate Temporal first if recovery, timers, or human-wait requirements
  exceed what this baseline can demonstrate; let it dispatch bounded
  LangGraph activities without owning Factory decisions.
- **Alternatives:** Temporal on Kubernetes supplies durable history
  and scheduling with a separate operational dependency. Dapr Workflow is
  another control-plane option where Dapr is already operated. More separate
  service deployments strengthen some trust boundaries but increase identity
  and transport management.
- **Dependencies:** CF-P05, CF-P07, CF-P08, CF-P11, CF-P17, CF-P18, and
  CF-P21 define contracts, APIs, control-plane needs, budgets, isolation,
  state retention, and operational objectives.
- **Validation next:** Decide deployment and service-account boundaries,
  transport and dispatch, database placement and failover, backup and upgrade
  policy, recovery objectives, and capacity targets. Validate resume after
  worker loss or restore, budget preservation, reconciliation of uncertain PR
  or model effects, durable human waits, and blocking on incompatible
  checkpoints or rollouts.

### CF-P20: Management Portal authorization

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟡 Untested.

- **Context:** The independent [Management Portal](./Summary.md#management-portal)
  reads Factory status and sends operational requests through Code Factory APIs.
- **Risks:** Data access and control are different permissions; an
  administrative UI must not turn read access into execution or approval rights.
- **Constraint:** Select identity and session policy, role and object
  scopes, tenant checks, delegation, privileged operations, and audit events.
  Portal access confers no Issue or PR authority, runtime console access, or
  ability to bypass gates or budgets.
- **Recommended default:** Use organizational single sign-on with OpenID
  Connect and map approved groups to scoped Code Factory roles. Enforce
  default-deny checks in the API for action, object, and tenant on every
  request, not in the UI alone. Separate read-only status and evidence access
  from Platform Administrator operations. Require step-up authentication for
  sensitive configuration changes, and verify the recorded blocker condition,
  expected state revision, and remaining budget on resume. Audit privileged
  requests and authorization denials with actor, target, reason, and outcome.
- **Alternatives:** Scoped role-based access control is simpler
  initially; an external attribute-based policy engine may suit complex
  delegation. Require two-person approval instead of step-up alone for
  selected high-impact actions if risk warrants it.
- **Dependencies:** CF-P09, CF-P10, CF-P07, CF-P11, CF-P18, and CF-P21 define
  roles, portal capabilities, APIs, resume budgets, evidence access, and
  operational signals.
- **Validation next:** Decide the identity provider, role-action and evidence
  matrix, delegation and emergency access, added-approval operations, session
  lifetime, revocation, and reauthentication. Validate that readers cannot
  submit controls, expired or out-of-scope requests neither reveal data nor
  mutate state, and authorized resume still enforces blockers, gates, and
  budgets.

### CF-P21: Observability and service-level objectives

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟡 Untested.

- **Context:** The [retry and budget policy](./Summary.md#idempotency-and-finite-retries)
  distinguishes infrastructure faults from rework, human waits, and blockers.
- **Risks:** Without separate signals, a long review wait can look
  like an outage and retries can hide a failing integration.
- **Constraint:** Define signal schemas, correlation, dashboards,
  alerts and incident ownership, and service-level indicators (SLIs) and
  objectives (SLOs) for task progression, gates, inference, and external
  integrations. Telemetry is not the authoritative audit record.
- **Recommended default:** Use structured logs, metrics, and distributed
  traces correlated by task, iteration, stage, and logical operation, with
  restricted evidence links. Keep high-cardinality IDs out of metric labels
  and omit sensitive payloads. Measure Factory-controlled progression time
  separately from end-to-end and human wait time; gate evaluation availability
  and latency by valid verdict returned (including `REVISE` or `BLOCK`);
  inference by valid response and latency, tracking errors and unknowns; and
  provider integration by intake freshness and confirmed publication rate.
  Count logical operations for success rates and track attempts separately.
  Assign dashboards and alert runbooks to named boundary owners with an
  on-call escalation path.
- **Alternatives:** Synthetic probes give early dependency signals
  but do not replace real task-path measures. End-to-end-only SLOs are simpler
  to communicate but make it harder to attribute failure and waiting.
- **Dependencies:** CF-P03, CF-P08, CF-P11, CF-P12, CF-P16, CF-P18, and
  CF-P19 define trace identity, control-plane operations, retries, provider
  outcomes, inference, retention, and topology.
- **Validation next:** Decide eligible populations, sampling windows, SLO
  targets and alert thresholds, external-outage ownership, escalation, and
  telemetry access. Validate that dashboards distinguish rejected patches,
  human waits, gateway timeouts, and publication failures; duplicate attempts
  do not inflate success; and alerts identify an owner, runbook, and
  payload-safe logical trace.

### CF-P22: Tenancy, cost, and quotas

**Status: OPEN / NOT RESOLVED / NOT IMPLEMENTED.** Confidence: 🟡 Untested.

- **Context:** [Configuration and permission boundaries](./Summary.md#deployment-and-configuration)
  apply even when only one tenant is admitted. Model, compute, and storage
  consumption still need attribution and limits.
- **Risks:** Shared credentials or unbounded work can expose data or
  exhaust capacity or spend before adding another tenant.
- **Constraint:** Choose the initial tenant trust and isolation boundary,
  resource ownership and usage attribution, and minimum admission and runtime
  guardrails. Broader multi-tenant allocation, priority, fairness, billing,
  and quotas are separate decisions to revisit when demand is known.
- **Recommended default:** Admit one explicitly configured tenant per
  deployment for the first slice. Scope repositories, credentials, tasks,
  evidence, and usage records to that tenant. Attribute model usage, compute,
  and storage to task and tenant where measurable; mark unknown usage or
  estimated spend rather than reporting it as zero or billed cost. Enforce
  bounded per-task and deployment guardrails, including concurrency and call
  budgets, and persist reservations and usage across retries and restarts.
  Defer chargeback and multi-tenant scheduling.
- **Alternatives:** Separate deployments per tenant reduce shared
  exposure with higher operating cost. Shared infrastructure with logical
  tenant isolation improves utilization but needs reviewed cross-tenant
  controls and explicit fair-share and quota policies.
- **Dependencies:** CF-P09, CF-P11, CF-P12, CF-P16, CF-P17, CF-P18, and
  CF-P19 define role, budget, repository, model, sandbox, evidence, and
  topology boundaries.
- **Validation next:** Decide initial tenant identity and trust, permissible
  shared services, usage and price sources, hard or soft budgets, numeric
  limits, and the trigger to revisit multi-tenant policy. Validate that
  cross-tenant requests are denied before access, exhausted budgets stop
  dispatch, replay cannot reset or double-count usage, and operators can
  distinguish measured usage, estimates, and unknowns.

## Deferred implementation details

These are deliberately unspecified implementation details inside open
proposals, not rejected or approved decisions. CF-P16 through CF-P19 govern
model, execution, evidence, and topology policy; CF-P03, CF-P05, CF-P07, and
CF-P18 govern the records and ownership their implementation depends on.

| Topic | Why it remains unspecified |
| --- | --- |
| Concrete backend/model, sandbox runtime and image, database engine, serializers, and deployment service count | Select only after the linked contracts, trust boundaries, recovery needs, and acceptance tests are approved. |
| Numeric call, cost, concurrency, retention, recovery, and availability limits | Calibrate after the risk classes, expected workload, and SLI/SLO objectives are decided. |
| Broader multi-tenant allocation, fairness, billing, and chargeback | Defer broader policy; the initial tenant and guardrails still require CF-P22 approval. |

## What's next?

1. **CF-P01, CF-P02, and CF-P13–CF-P15:** Who can authorize `READY`, own and
   decompose work, and issue revision-bound gate verdicts?
2. **CF-P03, CF-P04, CF-P12, and CF-P18:** Which systems own trace and review
   state, how are comments routed, and which repository/PR authority and
   retention rules govern publication?
3. **CF-P05–CF-P07:** Which record, module, adapter, and configuration
   guarantees make replacement safe without widening authority?
4. **CF-P08, CF-P11, CF-P16, CF-P17, and CF-P19:** Which model, isolation,
   retry, and recovery guarantees require a runtime or durable control plane?
5. **CF-P09, CF-P10, and CF-P20–CF-P22:** Which identities and operator
   controls are allowed, and what observability, tenancy, and quota boundaries
   support them?
6. **Walkthrough:** Exercise one cross-domain task with a revoked source,
   rejected result, worker interruption, scope-changing comment, concurrent
   PR update, and blocked resume.
