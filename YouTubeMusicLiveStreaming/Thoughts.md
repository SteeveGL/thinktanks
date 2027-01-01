# Thoughts — YouTube Music Live Streaming

*Raw, organized exploration. This is the trail; [Summary.md](./Summary.md) is
the current distillation.*

## 2027-01-01 — Creative and system framing

1. The format is original music, a YouTube livestream, and a live animated stage.
   It was first conceived as a real-time 3D scene with dancing audience characters
   that remain in the camera frame.
2. “One character per viewer” must not be claimed. YouTube supplies an aggregate
   estimate, not a current roster. The portal is required to support reliable
   identified participation and per-user lifecycle.
3. The portal is the first-class presence and interaction system. It needs
   explicit account/profile sign-in or guest identity, informed opt-in, unique
   avatar assignment, heartbeats, join/leave/disconnect state, bounded
   interactions, queue/moderation/capacity, privacy controls, and secure renderer
   delivery.
4. YouTube remains the video/audio distribution service and aggregate audience
   source. It may drive anonymous, approximate count-based dancers.
5. Anonymous estimate dancers are not portal participants, not named, and not
   evidence of exact physical attendance. Portal avatars are identified through
   a separately consented process and labeled as such.
6. Chat may remain a secondary interaction source. A public chat event proves
   recent activity by that actor, not continued viewing. Missing chat is not a
   leave.
7. Analytics can explain a completed stream but cannot create live individual
   presence.

## 2027-01-01 — Chat as a bridge, not a presence system

Commands are interesting when they make the YouTube experience useful without
pretending YouTube chat can own participant identity. The design should treat
chat as a secondary, bounded interaction surface and a handoff toward the
required portal.

- Unlinked MVP commands are `!join`, `!help`, `!now`, `!next`, `!vote`,
  `!rules`, `!privacy`, and `!report`.
- `!join` should return a portal URL or expiring one-time activation code.
  Receiving or posting that command must not create or link an account, avatar,
  session, or presence.
- Portal-linked commands are `!dance`, `!avatar`, `!color`, `!effect`, `!move`,
  `!photo`, and `!leave`, but only after deliberate portal identity/opt-in and a
  verified, revocable link. `!leave` requests explicit portal removal; silence
  remains unrelated to departure.
- Global audience interactions can include safe allowlisted lighting/effects,
  voting, encore, moderated track requests, BPM, and credits. They affect a
  published event/global scope, not a chat author's presence or avatar.
- A chat author identifier, display name, image, payment, or naming similarity is
  chat-scoped. It is not portal identity, not evidence of a match, and not
  presence.

The command path needs per-author cooldowns, global rates, strict allowlists,
event/command scope, idempotency and replay/duplicate protection, bounded queues,
moderation, observable failure and availability responses, cancellation/expiry,
operator controls, and an emergency disable per command family. Responses should
work on mobile as one line and distinguish success from queued, unavailable,
moderated, disabled, or failed. No silent or success-shaped fallback is honest.

Command data flow is: chat event → parser and stream scope → allowlist/rate/
duplicate checks → public response or explicit portal handoff → for a linked
command, portal link/consent/session checks → queue/moderation/capacity checks →
authorized renderer event → bounded visual result or explicit failure. The
portal-to-renderer validation boundary remains required even for linked chat.

Later cosmetic possibilities worth testing separately are premium colors/effects,
a member avatar, supporter acknowledgment, a reserved themed area, and a
commissioned avatar/scene. Every offer must be transparent, cosmetic, bounded,
non-random, non-competitive, and free of gambling, loot boxes, and pay-to-win.

Launch recommendation: rehearse the unlinked MVP and safe global interactions
first, then add verified linked controls. Keep paid cosmetics out of the first
pilot. Rehearse command storms, disconnects, duplicate votes/effects, queue
saturation, expired codes, revoked links, moderator action, bot failure, and
emergency disable before public use.

## Portal behavior to validate

- A guest identity is not anonymous in the technical sense: it still needs a
  unique, scoped session, abuse controls, consent record, avatar mapping,
  retention boundary, and deletion/revocation behavior.
- The unique-avatar rule needs collisions, reconnects, abandoned sessions, and
  the boundary between unique per event and reusable after release.
- Heartbeat absence should become a timeout state rather than a fabricated
  voluntary leave. Reconnect grace can keep the same avatar within a bounded
  window.
- A queue is part of the product, not only infrastructure. Participants need an
  understandable waiting, admitted, active, disconnected, moderated, expired,
  revoked, and deleted state.
- Every free or paid interaction needs a type, scope, price, duration, rate
  limit, capacity effect, moderation rule, idempotency key, fulfillment state,
  and failure/refund path.
- Secure portal-to-renderer delivery likely needs producer authentication,
  scoped renderer authorization, signed or otherwise integrity-protected
  events, freshness, ordering/versioning, schema checks, replay defense, and an
  auditable revocation path. Exact mechanisms remain unselected.
- A renderer that loses portal connectivity should show a degraded/disconnected
  state rather than invent joins, leave participants frozen indefinitely, or
  replay stale authority.

## Source and state separation

| Source | Unit | Label | Presence claim |
| --- | --- | --- | --- |
| Portal session | Opted-in user/session | Portal-identified dancer | Exact only inside the portal's heartbeat/lifecycle model |
| YouTube concurrent snapshot | Aggregate count | Anonymous generated crowd + estimate | Approximate visualization; no identities or census |
| YouTube chat event | Public event actor | Recent chat activity | Activity only |
| YouTube Analytics | Aggregate report | Post-stream analysis | No live individual presence |

Portal and YouTube identity must not be linked merely because a name, profile
image, purchase, or chat handle appears similar. Any link requires a separate,
explicit, verified consent and a narrowly defined purpose.

## Rendering thoughts

- Compute dance time from the exact production music clock used for broadcast.
- Place portal arrivals deterministically, but solve the camera from the
  complete projected character and floor bounds before smoothing.
- Define renderer and effect capacity independently from aggregate crowd
  scaling. Admission and queue controls must protect identified avatars from
  silent capacity loss.
- Anonymous count-based dancers can be sampled, capped, simplified, delayed, or
  omitted under a persistent disclosure.
- Test growth and shrink curves, simultaneous portal admissions, reconnect
  storms, heartbeat loss, event replay, queue release, moderation removal,
  anonymous-count spikes, chat reconnect, audio loss, and long inactivity.

## Monetization direction

Revenue is an explicit objective. The portal may become the first-party home for
memberships, bounded cosmetic interactions, original digital purchases, event
tickets, and consent-based audience analytics. Voluntary support, platform
revenue, licensing, merchandise, sponsorships, commissions, and B2B events can
remain parallel experiments.

The first pilot should stay supportable: validate one clearly bounded commercial
offer, its fulfillment and support burden, and its contribution margin. A payment
provider should not be assumed to satisfy tax, refund, fraud, policy, or privacy
responsibilities by default.

Paid interactions must disclose the price, result, eligibility, duration,
moderation, availability, cancellation, failure, and refund behavior before
purchase. They cannot manipulate another person's avatar, buy identity or
presence, or introduce random/loot-box/pay-to-win mechanics.

First-party analytics must mean a disclosed portal relationship, a clear
purpose, a bounded retention period, and a deletion/opt-out path. Aggregate
analytics must not silently become individual profiling or retargeting.

## Privacy and security considerations

- Separate portal account/session, presence, interaction, consent, moderation,
  analytics, and commerce records by purpose and access.
- Prefer ephemeral heartbeat and live scene state. Preserve only the evidence and
  audit records that have an approved operational or legal purpose.
- Revocation must stop portal event delivery and collection, then run the
  documented deletion/anonymization process. A hidden avatar alone is not
  enough.
- Do not log full tokens, profile data, precise device details, or raw commerce
  payloads unnecessarily.
- Threat-model forged events, replay, account/session theft, guest abuse,
  moderation bypass, queue manipulation, duplicate fulfillment, chargeback
  abuse, and renderer credential exposure.
- Verify how each selected provider handles data export, deletion, incidents,
  access, retention, availability, subprocessors, and service termination.

## Risk register seed

| Risk | Early mitigation question |
| --- | --- |
| Portal is treated as an enhancement | Can the design function as identified presence without it? It must not. |
| Anonymous estimate dancers look like identities | Are the aggregate estimate, approximation policy, and stale state persistently visible? |
| Portal heartbeat is overclaimed | Do UI and event semantics distinguish healthy, disconnected, timed out, and left? |
| Renderer trusts stale or forged events | Are credentials scoped, events fresh/authenticated, state transitions valid, and replay blocked? |
| Queue drops or false-fulfills an interaction | Does each state have an observable result, retry, refund, or cancellation path? |
| One participant consumes many identities | Which account/guest, rate, device, and abuse controls apply without hidden fingerprinting? |
| Moderation conflicts with consent or deletion | Can a moderated removal, user revocation, and legal deletion be independently represented and audited? |
| Commerce creates an implied presence claim | Is separate opt-in enforced at every avatar-admission path? |
| First-party analytics becomes profiling | Are purpose, fields, retention, access, opt-out/deletion, and aggregation limits approved? |
| Provider assumptions create policy/tax liability | Who owns each payment, refund, ticket, tax, privacy, policy, and support obligation? |
| YouTube chat is mistaken for presence | Is it labeled “recent activity,” with no departure inferred from silence? |
| `!join` silently links or creates an avatar | Is every state change gated by portal identity, explicit opt-in, and verified linking? |
| Chat author becomes a portal identity hint | Are identifiers/source labels isolated, and is silence irrelevant to presence lifecycle? |
| Command storm or retry duplicates an outcome | Do cooldown, global rate, idempotency, queue, expiry, and replay controls hold under load? |
| Chat command reports false fulfillment | Is success emitted only after an observable result, with one-line queue/unavailable/failure responses? |
| Linked chat bypasses portal controls | Does each command revalidate link, consent, session, scope, and capacity at the renderer boundary? |
| Premium cosmetics become gambling or pay-to-win | Are price/outcome deterministic and bounded, with no random reward, priority, competitive access, or identity purchase? |
| Camera crops admitted characters | Does the bound solver include every active portal character through all transitions? |
| Revenue hides operating cost | Are fees, refunds, support, moderation, rights, fulfillment, and production time measured by offer? |

## Measurement questions

Track YouTube aggregate audience separately from portal metrics:

- average/peak viewer estimate, viewer-hours, return/retention, and public chat
  activity;
- portal unique opted-in sessions, joins, leaves, disconnects, timeouts,
  reconnects, active time, and capacity/queue outcomes;
- interaction attempts, success/failure, moderation, cancellations, refunds,
  and conversion by offer;
- command recognition, denials, deduplication, cooldown/global-rate limiting,
  queue latency, fulfillment, failure, disable, and reporting by command;
- `!join` URL/code handoffs, activation/expiry, explicit links, revocations, and
  abandonment without describing any of them as portal presence by default;
- command response latency, duplicate-delivery rate, global-effect saturation,
  operator interventions, and emergency-disable activations;
- memberships, churn, ticket fulfillment, digital delivery, and analytics
  consent/withdrawal;
- platform/payment fees, fraud, support, moderation, rights, fulfillment,
  production cost, and margin.

Every metric needs a source, definition, window, denominator, retention policy,
and known privacy limitation.

## Alternatives to compare

- Durable accounts versus one-event guest sessions, or a layered combination.
- WebSocket/SSE-style transport versus brokered event delivery, considering
  ordering, reconnect, replay defense, and renderer failure.
- Centralized portal avatar ownership versus renderer-side assignments from a
  signed allowed inventory.
- Procedural, authored, or hybrid motion.
- Anonymous count represented by dancers, lighting, density, text, or a mix.
- Portal participant queueing versus a fixed event reservation model.
- Secondary chat used for effects only, temporary activity avatars, or omitted
  from the scene.
- Which command families are available during each stream phase, and which are
  separate global interactions rather than linked identity mutations.
- Which single portal commercial offer best tests audience value and cost.

## Open questions

- What account/guest, avatar, consent, heartbeat, and lifecycle choices meet the
  first private rehearsal?
- What renderer event schema and secure delivery boundary are practical at the
  measured volume and latency?
- What display-name, alias, profile-image, and accessibility defaults protect
  participants?
- What interaction, queue, capacity, moderation, and refund state machines must
  operators be able to observe?
- Which commercial provider stack owns payment, refunds, chargebacks, tax,
  ticketing, delivery, customer support, and analytics consent?
- What exact privacy, deletion, revocation, retention, and appeal workflow is
  exposed to portal users?
- Which count-to-crowd policy and chat-activity policy remain honest and
  performant?
- What target audience, capacity, stream duration, cadence, and production
  budget define load acceptance?
- Which exact command arguments, allowlists, scopes, cooldowns, global rates,
  queue limits, expiry rules, and mobile one-line replies fit the load budget?
- Which expiring activation flow and portal UI makes linking, unlinking,
  revocation, and identity separation understandable?
- Which report categories, moderation states, audit records, appeal path, and
  emergency-disable responsibility are supportable live?
- Does any later paid cosmetic provide disclosed value without randomness,
  unfair priority, competitive advantage, or pay-to-win?

These are questions, not instructions to scrape data, infer viewers, select a
stack, or begin a public stream.

## 2027-01-01 — Later discussion: provisional production baseline

The hardware conversation is a benchmark target, not a purchase endorsement.
For an MVP targeting 1080p30 around 50 agents, the working baseline is:

- modern 6-core/12-thread CPU;
- 32 GB RAM;
- dedicated GPU with at least 8 GB VRAM;
- 1 TB NVMe;
- USB audio interface;
- wired Ethernet with 15 Mbps or more upload, preferably 20+ Mbps;
- separate 2-vCPU/4-GB-RAM/40-GB portal host; and
- a 60-minute continuous rehearsal with no frame or audio drops and measured
  headroom rather than operation at the edge of capacity.

Tesla P4 is conditionally interesting as a headless encoder or secondary
accelerator. Sole-GPU use is riskier and should not be assumed: benchmark passive
cooling, no display outputs, Pascal age, server-driver constraints, renderer
compatibility, encoding, and thermal headroom. Any one failure means this is not
a suitable sole GPU for the target.

## 2027-01-01 — Later decision: prefer 2D isometric for the MVP

The MVP visual preference changed after the original 3D concept. A 2D-isometric
stage is now preferred because it can validate audience, community, and revenue
with lower production and hardware risk. This narrows implementation scope, not
the retained all-in-frame, unique-character, music-synchronized creative goal.
A future 3D migration remains possible.

Implementation ideas to validate rather than declare settled include:

- sprite or cel animation;
- deterministic depth sorting;
- draw-call batching or instancing;
- unique palettes and accessories;
- beat-synchronized motion;
- dynamic camera zoom;
- bounded effects originating from the portal or chat bridge; and
- high-crowd-capacity testing, including degradation and overflow behavior.

The private rehearsal should compare actual frame pacing, crowd capacity,
legibility, scene composition, encoding, thermals, and upload/network headroom
against the provisional hardware baseline.

## 2027-01-01 — Later strategy: multistreaming after MVP validation

Multistreaming is technically feasible later through restreaming or multi-output,
but it is not part of the initial product. A future design must:

- budget the multiplied upload stream and preserve headroom;
- label counts and audience activity by source;
- never deduplicate viewers across platforms into a claimed exact census;
- normalize chat through platform-specific adapters;
- check monetization, rights, music, platform policy, and exclusivity per platform;
- isolate one destination's failures from the others; and
- retain the portal as canonical interactive identity, presence, consent, and
  commerce authority.

The recommended initial scope stays YouTube plus the external portal. Adding
another destination is a later operational and policy decision, not a
contradiction of that scope.
