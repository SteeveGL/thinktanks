# MVP implementation plan

## Purpose

Validate one sustainable live experience:

- Original music streamed on YouTube.
- A 2D-isometric dance floor driven by a shared music clock.
- Anonymous dancers driven by YouTube's aggregate concurrent-viewer estimate.
- Identified avatars and reliable interactions supplied by a required external
  portal.
- YouTube chat used as a bounded interaction bridge, never as presence.
- Audience, operating, and monetization hypotheses tested before expansion.

This plan selects no production stack. It defines the work and evidence needed
to select one.

## Scope

### MVP includes

- One YouTube stream plus one external portal.
- 1080p30 as a provisional output target.
- A roughly 50-agent initial benchmark, not a promised production limit.
- A guest-first, account-first, or layered identity model chosen at Gate G0.
- Explicit consent, avatar selection, heartbeat, lifecycle, capacity, moderation,
  revocation, and deletion.
- A separately labeled anonymous crowd and portal-identified population.
- Unlinked commands: `!join`, `!help`, `!now`, `!next`, `!vote`, `!rules`,
  `!privacy`, and `!report`.
- Linked commands after verified portal opt-in and linking.
- Private rehearsal, controlled public pilot, operator controls, and incident
  recovery.
- Non-paid public operation first.

### MVP excludes

- Real-time 3D rendering.
- Multistreaming.
- Exact one-avatar-per-YouTube-viewer behavior.
- Silent-viewer inference, scraping, fingerprinting, or exact chat presence.
- Public paid interactions during the first pilot.
- Automatic identity linking from a chat message, `!join`, payment, or name match.
- Gambling, randomized rewards, loot boxes, pay-to-win, identity sales, or
  control of another participant.
- Hardware purchases before measured benchmarks.

## Architecture and authority

```text
Original music
  ├─ shared production clock → beat/tempo/section/energy signals
  └─ broadcast audio ────────→ encoder → YouTube

External portal
  identity + consent + avatar
    → queue/capacity
    → heartbeat/lifecycle
    → moderation
    → bounded interactions
    → authenticated, versioned, replay-protected renderer events

YouTube aggregate estimate
  → smoothing/sampling/staleness policy
  → anonymous generated crowd

YouTube chat
  → parser + allowlist + rate/duplicate controls
  → public reply, safe global action, or portal URL/code handoff
  → linked request only after portal verification

Renderer
  anonymous crowd + portal avatars + bounded effects
    → placement + isometric depth sorting
    → all-in-frame camera
    → 2D render + captured output
```

| Concern | Authority |
| --- | --- |
| Video/audio delivery | YouTube |
| Aggregate audience estimate | YouTube, visualized approximately |
| Identified identity, consent, and presence | Portal |
| Avatar and lifecycle | Portal |
| Interaction capacity and moderation | Portal/operator policy |
| Chat identity | YouTube chat scope only |
| Scene placement and presentation | Renderer, within admitted contracts |
| Commerce, if later enabled | Separate portal commercial subsystem |

The renderer must fail closed on invalid credentials, consent, schema,
freshness, ordering, capacity, duplicate state, or revocation.

## Phase 0: contracts and stack decision

### Deliverables

1. Requirement-to-acceptance traceability.
2. Participant lifecycle states:
   `waiting`, `admitted`, `active`, `disconnected`, `reconnecting`, `timed_out`,
   `left`, `moderated`, `expired`, `revoked`, and `deleted`.
3. Interaction states:
   `received`, `queued`, `admitted`, `moderated`, `rejected`, `fulfilled`,
   `failed`, `cancelled`, and `expired`.
4. Source-separated data classification, purpose, and retention schedule.
5. Versioned portal-to-renderer event envelope.
6. Versioned chat-command contract.
7. Count-to-crowd, camera-safe-area, queue, overflow, and emergency-disable
   policies.
8. Threat model covering forged events, replay, command storms, guest abuse,
   moderation bypass, queue abuse, stale consent, and secret leakage.
9. Candidate renderer/stack scorecard.

Each portal event must carry at least a contract version, event/stream scope,
idempotency key, event type, sequence or order reference, scoped session target,
consent/moderation state, issued and expiry time, integrity evidence, payload
version, and audit correlation ID.

Lifecycle rules:

- Missing heartbeats create a disconnected or timed-out state, not a voluntary
  leave.
- Reconnect within an approved grace window may recover the same session.
- Explicit leave ends admission immediately.
- Revocation stops collection and event delivery before deletion/anonymization.
- Chat silence has no lifecycle meaning.

### Renderer and stack checkpoint

Compare candidates with the same workload:

- 2D-isometric depth sorting and dynamic placement.
- Sprite/cel pipeline and batched rendering.
- Provisional 50-agent scene plus overload growth.
- Shared music clock and beat test signals.
- Dynamic all-in-frame camera.
- Portal event ingestion, reconnect, replay, and revocation.
- Headless/OBS-compatible capture.
- Diagnostics, operator controls, maintainability, security, and 3D migration
  seams.

### Gate G0

Proceed only after contracts, lifecycle semantics, privacy boundaries, threat
model, and the measured stack/renderer decision are approved. A missing
identity, consent, freshness, or trust decision is `UNKNOWN`, not a pass.

## Phase 1: renderer proof

### Deliverables

- Isometric floor, placement zones, depth sorting, and safe-margin camera.
- A small set of beat-driven dancer animations.
- Palette, clothing, and accessory variation.
- Visible distinction between anonymous and portal populations.
- Synthetic aggregate-count and portal-event drivers.
- Frame-time, draw-call, CPU/GPU/memory, audio-drift, camera-bound, and dropped
  frame diagnostics.
- Degraded states for overload, stale data, portal disconnect, and capture loss.

### Test cases

- Zero, typical, 50-agent, and overload scenes.
- Simultaneous additions, removals, reconnects, and invalid events.
- Rapid camera growth and shrink.
- Beat test signals with known timing.
- Malformed, stale, replayed, revoked, duplicate, and over-capacity events.
- Long inactivity and transport failure/recovery.

### Gate G1

The proof completes a 60-minute no-crash render test, keeps every admitted
character in frame, preserves population labels, and discloses overflow rather
than silently dropping identified participants.

## Phase 2: music, crowd, and camera

### Deliverables

- Shared production-audio clock integration.
- Tempo, beat, section, and/or authored-cue adapter.
- Safe idle/degraded behavior for missing or low-confidence timing.
- Aggregate count smoothing, sampling, cap, stale, and omission policy.
- Separate anonymous and identified capacity accounting.
- Camera solver based on complete active bounds and safe margins.

### Failure policy

| Failure | Required behavior |
| --- | --- |
| Audio loss | Alert operator and use safe idle motion; do not claim synchronization |
| Clock drift | Enter visibly degraded state; do not silently resynchronize |
| Stale viewer count | Label stale state or omit the estimate according to policy |
| Count spike | Sample/cap anonymous crowd without displacing admitted portal users |
| Camera saturation | Queue or disclose overflow instead of cropping |

### Gate G2

Music timing, aggregate crowd behavior, and camera transitions pass tolerance,
honesty, and frame-pacing checks on the benchmark machine.

## Phase 3: portal MVP

### Required features

- Selected identity mode.
- Explicit, granular participation and display consent.
- Scoped session key and avatar selection/assignment.
- Join, leave, heartbeat, reconnect, disconnect, timeout, moderation, revocation,
  and deletion.
- Capacity-aware queue and admission.
- Participant-visible state and recovery guidance.
- Bounded free interactions for the first public pilot.
- Report, moderation, audit, appeal, suspension, and emergency controls.
- Secure renderer event delivery.

### Deliverables

- Mobile-friendly portal UX and concise privacy/consent copy.
- Avatar inventory, collision, release, alias, and accessibility policy.
- Heartbeat, reconnect, timeout, queue, and capacity configuration.
- Operator panel for population, queue, renderer connection, moderation, and
  command availability.
- Revocation and deletion workflow.
- Retention and purpose map.
- Integration tests for duplicate, replay, stale, unauthorized, revoked, and
  malformed events.

### Acceptance

- No avatar appears before scoped identity, affirmative presence consent, and
  avatar assignment.
- Viewing, chatting, paying, or receiving a join code cannot create presence.
- Timeout differs from explicit leave and moderation removal.
- Revocation stops future collection and event delivery.
- Hiding an avatar without stopping processing is a failure.
- Renderer outage never invents joins or leaves.

### Gate G3

Private participants may enter only after identity, consent, lifecycle, queue,
moderation, revocation, deletion, and renderer-boundary tests pass.

## Phase 4: YouTube integration and chat bridge

### MVP command catalogue

| Command | Result |
| --- | --- |
| `!join` | Return a portal URL or expiring one-time code only |
| `!help` | Return a short public command summary |
| `!now` | Return current public track/segment information or unavailable |
| `!next` | Return available schedule information or unavailable |
| `!vote` | Submit one bounded, allowed, deduplicated vote |
| `!rules` | Return a short rules link/summary |
| `!privacy` | Return privacy information and source separation |
| `!report` | Create a bounded report handoff |

Portal-linked commands remain disabled until verified explicit linking:
`!dance`, `!avatar`, `!color`, `!effect`, `!move`, `!photo`, and `!leave`.

### Processing pipeline

1. Receive a stream-scoped chat event.
2. Parse a strict allowlist and bounded arguments.
3. Apply per-author and global cooldown/rate controls.
4. Deduplicate with an idempotency key.
5. Return an honest public result or portal handoff.
6. For linked commands, validate link, portal session, consent, scope, moderation,
   queue, freshness, and capacity.
7. Emit an authenticated renderer request.
8. Confirm only an observable outcome; otherwise return queued, unavailable,
   moderated, expired, failed, or disabled.

### Required controls

- Per-author and global rates and cooldowns.
- Burst protection and bounded queues.
- Strict command/argument allowlists.
- Duplicate, replay, and out-of-order protection.
- Moderator approval or preselection for disruptive effects.
- Explicit command availability and failure responses.
- Per-command and global emergency disable.
- Mobile-readable one-line responses.
- Chat silence with no lifecycle meaning.

### Gate G4

Enable linked commands only after unlinked commands, privacy, duplicate handling,
command storms, queue saturation, failure replies, moderation, and emergency
disable pass private rehearsal.

## Phase 5: production and hardware rehearsal

### Deliverables

- Music/audio/video routing and capture.
- OBS or equivalent scene collection and operator surface.
- Separate labels for anonymous estimate, portal population, and recent chat
  activity.
- Preflight, live, recovery, and shutdown checklists.
- Audio-loss, encoder-overload, portal-outage, bot-outage, and network procedures.
- Stream-key/credential handling and incident evidence policy.
- Recording, monitoring, moderation, support, and backup responsibilities.

### Provisional hardware benchmark

Test:

- Modern 6-core/12-thread CPU.
- 32 GB RAM.
- Dedicated 8 GB+ GPU.
- 1 TB NVMe plus recording capacity.
- USB audio interface with direct monitoring.
- Wired upload of at least 15 Mbps, preferably 20+ Mbps.
- Separate portal host around 2 vCPU, 4 GB RAM, and 40 GB storage.
- 1080p30, roughly 50 agents, for 60 continuous minutes.
- CPU, GPU, memory, thermals, audio, encoder, storage, and upload headroom.

Tesla P4 is conditional: test it only as a headless encoder or secondary
accelerator. Verify passive cooling, server-driver/display behavior, renderer
compatibility, encoder support, thermals, and headroom. Do not assume it can be
the sole rendering and encoding GPU.

### Gate G5

Proceed only after the full rehearsal shows no unresolved audio drift/clipping,
excessive frame drops, crop events, encoder saturation, network exhaustion, or
unexecutable recovery procedure.

## Phase 6: private pilot

### Exercises

- Normal and capacity-controlled joins/leaves.
- Selected identity flow.
- Disconnect, timeout, reconnect, and revocation.
- Duplicate/replayed delivery.
- Command storms and denied/disabled states.
- Portal, renderer, bot, audio, encoder, and network failure.
- Moderation removal and appeal.
- Deletion before, during, and after a stream.
- Aggregate-count loss, stale state, spikes, and zero.
- Camera growth, removal, overflow, and emergency disable.

### Metrics

- Frame, audio, and encoder errors.
- Synchronization observations.
- Event and command latency/rejection.
- Duplicate-effect rate.
- Queue wait and capacity rejection.
- Lifecycle disagreements.
- Moderation interventions and handling time.
- Revocation/deletion completion.
- Recovery time, operator workload, and alert usefulness.

### Gate G6

No unresolved false-presence, privacy, security, moderation, camera, audio, or
operability blocker may remain before limited public use.

## Phase 7: public non-paid MVP

### Launch scope

- One YouTube stream plus the required portal.
- A small, supportable participant cap.
- Persistent source and population labels.
- Approved unlinked commands.
- Linked commands only if G4 remains satisfied.
- Clear `!join`, rules, privacy, report, and opt-out paths.
- Moderation and production coverage throughout the event.
- No public revenue claim.

### Commercial validation checkpoint

After stable free operation, evaluate at most one transparent, bounded,
deterministic offer such as:

- A cosmetic interaction.
- A membership.
- An original digital purchase.
- A ticketed event.

Before a sale, approve providers, rights, price/result disclosure, availability,
fulfillment/failure, refund/cancellation, fraud/chargeback, tax, notices,
support, and data termination/export/deletion boundaries. A purchase must not
create identity, consent, or presence.

Measure conversion, revenue per 1,000 viewer-hours, ARPPU, fulfillment/refunds,
fees/tax, support and moderation burden, production cost, gross contribution
margin, churn, opt-outs, and deletions. These are validation results, not
forecasts.

### Gate G7

Stop commercialization when compliance boundaries are unapproved, support is
unsustainable, fulfillment is unreliable, or the offer creates implied presence,
random outcomes, unfair priority, or policy risk.

## Testing and observability

### Automated tests

- Command parsing and argument bounds.
- Rate-limit, cooldown, duplicate, and replay logic.
- Event schemas, freshness, sequence, and lifecycle transitions.
- Consent, entitlement, moderation, and revocation gates.
- Camera bounds, count mapping, and stale-state behavior.
- Queue/capacity and failure transitions.

### Integration tests

- Portal identity through renderer admission.
- Shared clock through encoded output.
- Aggregate count through anonymous crowd generation.
- Chat through global actions and explicit portal handoff.
- Linked command through portal authorization.
- Disconnect, reconnect, revocation, and deletion.

### Operational measurements

Keep source, window, denominator, retention, and privacy limitation attached to
every metric. Report aggregate YouTube, portal, chat, rendering, stream,
moderation, incident, and commercial measures separately. Logs must exclude full
tokens, private profile data, precise device data, and raw payment payloads.

## Skills and responsibility

Minimum coverage:

- Product/requirements owner.
- 2D renderer/animation engineer.
- Portal/backend/security engineer.
- Frontend/accessibility implementer.
- Streaming/audio/OBS operator.
- QA/load-testing engineer.
- Privacy/security reviewer.
- Live moderation lead plus fallback.
- Artist for sprites and environments.
- Commercial/policy/tax specialist before any sale.

One person may cover multiple roles only after workload is proven. The public
pilot should have separate production and moderation/control coverage.

## Delivery sequence

1. Resolve lifecycle, consent, source, event, chat, and privacy contracts.
2. Select the stack/renderer after comparable prototypes.
3. Prove 2D rendering, music, crowd, and camera behavior.
4. Build portal identity, consent, lifecycle, queue, moderation, and secure
   events.
5. Integrate YouTube aggregate data and the chat bridge.
6. Build stream production and operator controls.
7. Benchmark the complete system and hardware.
8. Run private pilot and failure exercises.
9. Launch the public non-paid YouTube + portal MVP.
10. Decide whether one commercial experiment is justified.
11. Evaluate 3D and multistreaming separately.

## Future options

### 3D migration

Keep renderer events, identity/lifecycle semantics, shared production clock,
avatar abstractions, camera contracts, moderation, and capacity independent of
the 2D renderer so a later 3D implementation can replace only the visual layer.
Do not migrate merely because 3D was the original concept.

### Multistreaming

Before adding another platform, prove multiplied upload capacity, source-specific
counts with no cross-platform deduplication claim, normalized chat adapters,
separate policy/music/exclusivity/monetization checks, and isolated destination
failure. The portal remains the canonical identified presence system.

## Overall gate rule

A phase is complete only when its deliverables, failure cases, telemetry, and
operator procedure pass with recorded evidence. A changed contract invalidates
affected downstream results.
