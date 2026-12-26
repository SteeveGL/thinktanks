# Thoughts — Code Factory

*Exploration in the order it was considered during this write-up, not a
transcript or decision log. See [Summary.md](./Summary.md) for the current
distillation.*

## 2026-12-26

1. **Start at `READY`, not with an unqualified brief.** That gives the Factory a
   clear place to start without making it responsible for upstream intake. The
   unresolved part is what it can trust about a `READY` task. A task might be
   ready to plan yet still have an ambiguity that keeps it from being ready to
   execute.
2. **Decompose by domain, then check the seams.** A shared plan keeps
   cross-domain contracts visible but can become a bottleneck. Separate
   specialist plans make ownership clearer but can make incompatible assumptions.
   One option is to keep domain plans and review shared contracts together;
   that does not require all domains to run in parallel.
3. **Keep the two gates answering different questions.** The Preflight gate asks
   whether this is work the agents should undertake; the Quality gate asks
   whether the patch actually meets the accepted criteria. Per-task Preflight
   could let independent work proceed sooner; review of a whole plan could
   catch interactions earlier. Likewise, local checks can inform the Quality
   gate without proving the assembled patch works.
4. **Use the PR as a review surface, not the entire Factory record.** Putting
   every state in the project-management system would make progress visible
   but would couple internal gates to the provider's status vocabulary. A
   separate iteration record would preserve more detail but would need to stay
   correlated with the task and PR. Either way, verdicts that do not name a
   plan or patch revision are hard to trust after rework.
5. **A comment is feedback, not always a task.** Directly turning every comment
   into an edit is fast but can act on questions, stale diffs, or contradictory
   requests. Replanning every comment is safer for scope changes but wastes
   review on small in-scope corrections. A triage step could distinguish
   explanation, in-scope repair, and a request that needs a new scope decision.
6. **Borrow lessons, not the other session's stack.** `DualPhaseCoding` shows why
   an explicit handoff and bounded failure handling matter. Its day/night split,
   backend-first heuristic, and artifact choices answer a different problem.
   The first questions here are about the gates, the evidence they need, and the
   PR feedback boundary, not about which runtime should host them.
7. **2026-12-26 correction — three core modules (proposed, not implemented).**
   Separate the Issue Gateway from Agents and the Model Gateway.
   GitHub Issues is the first proposed issue provider adapter, not the gateway
   itself; Jira, Azure DevOps, Linear, and future providers use the same adapter
   interface. Repository workspace access has a separate interface. See the
   [module correction](./Summary.md#core-modules).
8. **Start with Kubernetes as the infrastructure target (proposed, not
   implemented).** For workflows that need infrastructure recovery or durable
   human waits, the
   [proposed ranking](./Summary.md#kubernetes-first-infrastructure) puts
   LangGraph + Temporal on Kubernetes first, LangGraph + Dapr Workflow second,
   and LangGraph + Kubernetes Jobs/PostgreSQL checkpoints third. Azure Durable
   Functions is not a Kubernetes-first recommendation.
   LangGraph is the proposed primary runtime inside Agents. The open question
   is how much durability the Factory needs beyond graph checkpoints. Temporal,
   if adopted, would be a hidden control plane outside the core modules. It
   would dispatch bounded LangGraph activities, not execute graph nodes or
   route individual agents.
9. **Separate user work from operations.** Developer / Project Manager controls
   the issue and PR; the Platform Administrator manages modules and the
   cluster. The independent [Management Portal](./Summary.md#management-portal)
   would use Code Factory APIs, status projections, and telemetry for
   operations, not the Temporal or Dapr UI.
10. **Separate infrastructure retries from application-level rework.** A worker
    interruption may warrant an activity retry; a rejected plan or a Quality
    gate verdict requiring revision needs rework or a blocker instead. Under the
    [proposed policy](./Summary.md#idempotency-and-finite-retries), Temporal
    would retry only retryable infrastructure or activity failures, never
    `ABORTED`, `BLOCKED`, `REJECTED`, or verdicts from either gate. LangGraph
    could retry model and tool calls within limits, but restarting either runtime
    would restore the remaining agent work budgets, not refill them.
