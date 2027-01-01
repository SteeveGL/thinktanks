# Summary — YouTube Music Live Streaming

*Single source of truth. Keep this current as the session converges; proposals
are not decisions.*

## Session goal

Stream the user's original music on YouTube while showing a real-time animated
stage. The original concept was a 3D floor, and that remains a possible future
upgrade. The preferred MVP is now **2D isometric**, chosen to validate audience,
community, and revenue with lower production and hardware risk.

Characters dance on and around the floor, the camera widens as the displayed
population grows, every displayed character remains visible, and dance motion
matches the music. Identified, opt-in audience members enter through a required
external portal, while YouTube distributes the video/audio and supplies only an
aggregate audience estimate for anonymous visual effects. Revenue generation is
an explicit objective, but the commercial model is a validation plan rather
than a forecast or promise of income.

## Confirmed audience model

> **Required architecture decision:** YouTube cannot provide reliable per-user
> presence or the interaction system this concept needs. The external portal is
> therefore mandatory and is the first-class system for identified audience
> identity, interaction, consent, and presence.

| Source | Authoritative role | Supported representation |
| --- | --- | --- |
| Portal account/profile or guest session | Identity, consent, avatar, interaction, and live presence source | Portal-identified/opt-in dancers with authenticated or explicitly scoped guest sessions |
| YouTube live stream | Video/audio distribution | No identified presence authority |
| YouTube concurrent viewer estimate | Aggregate audience source | Anonymous/generated count-driven dancers; approximate, adjustable, and separately labeled |
| YouTube live chat | Secondary interaction and portal-bridge source | Allowlisted commands, recent chat activity, or a separately verified portal link |
| YouTube Analytics | Delayed aggregate reporting | Post-stream analysis, never live individual presence |

YouTube's aggregate count and portal participants are not interchangeable.
Silent YouTube viewers are never identified or inferred. A playback can represent
multiple people, and an aggregate count change is not evidence of a particular
join or leave.

## YouTube chat command bridge

Chat is a YouTube-to-portal interaction bridge and a secondary interaction
layer. It is subordinate to the required external portal: chat cannot establish
reliable identity, presence, join/leave state, consent, or an avatar. The portal
remains authoritative for identified participation and lifecycle.

### MVP command catalogue

| Scope | Commands | Confirmed behavior boundary |
| --- | --- | --- |
| Unlinked MVP | `!join`, `!help`, `!now`, `!next`, `!vote`, `!rules`, `!privacy`, `!report` | Discover, request information, participate in bounded public actions, report concerns, or begin an explicit portal-link flow. |
| Portal-linked after explicit opt-in and verified linking | `!dance`, `!avatar`, `!color`, `!effect`, `!move`, `!photo`, `!leave` | Send a request for the currently linked, consenting portal session. `!leave` explicitly requests portal-session removal; missing commands never mean departure. |
| Global audience interaction | Safe/allowlisted lighting or effects, voting, encore, moderated track requests, BPM, and credits | Apply only within a published global scope and moderation/capacity policy; these are not per-viewer presence signals. |

`!join` returns a portal URL or one-time activation code. It must not silently
create or link an account, avatar, portal identity, guest session, or presence.
The one-time code is an explicit handoff input, not proof that the handoff was
completed. A chat author identity is useful only inside the chat context. It is
not portal identity, a profile match, a link hint, or presence evidence.

Before a portal-linked command can act, the participant must complete
portal-scoped identity, informed presence/interaction consent, avatar selection
or assignment, and a deliberate verified link. A person may unlink, revoke, or
leave without any inference from later chat silence. Unlinked and linked requests
must have distinct authorization, responses, audit fields, and failure states.

Later paid cosmetic possibilities are premium colors or effects, a member avatar,
supporter acknowledgment, a reserved themed area, and a commissioned avatar or
scene. These require a separate commercial decision and remain transparent,
cosmetic, bounded, non-random, non-competitive, and free of gambling, loot-box,
or pay-to-win mechanics. They do not buy presence, identity, priority over
others, control of another person, or guaranteed portal admission.

### Command processing contract

Every command processor must implement:

- strict command allowlists, argument bounds, stream/event scope, and separate
  chat-only versus portal-linked authorization;
- per-author and global cooldowns, burst/global rates, queue limits, backpressure,
  and honest unavailable or disabled responses;
- idempotency keys and duplicate/replay protection so retries do not duplicate an
  action, queue entry, vote, entitlement, or effect;
- ordered, observable states for received, queued, admitted, moderated, rejected,
  fulfilled, failed, cancelled, and expired requests;
- moderation, safe effect presets, operator intervention, reporting and audit
  paths, and an emergency disable for chat or each command family;
- authorization and state revalidation at the portal/renderer boundary, not
  trust in a command's chat provenance alone;
- short, accessible, mobile-friendly one-line responses with enough result detail
  to distinguish success, queue, unavailable, failure, unsupported, and linked
  action-required states; and
- no treatment of chat silence, missing permission, bot disconnect, invalid chat,
  or a command failure as portal departure.

## Portal responsibilities

The portal must provide:

- **Identity:** explicit account/profile sign-in or a separately scoped guest
  identity; no silent identity derivation from YouTube playback.
- **Informed opt-in:** specific notice and affirmative choice for the live
  representation, profile/avatar display, presence monitoring, interactions, and
  any analytics use. A YouTube chat, payment, or viewing action is not opt-in.
- **Avatar control:** unique avatar selection or assignment, conflict handling,
  stable session mapping, and defined display-name/image/alias behavior.
- **Presence:** real-time heartbeat, timeout policy, reconnect handling, and
  explicit join, leave, and disconnect state visible only within portal scope.
- **Interaction controls:** bounded free and paid interactions with rate limits,
  duration, price, eligibility, moderation, and fulfillment rules disclosed
  before use.
- **Queue and capacity:** admission queue, prioritization rules, renderer capacity
  limits, graceful overflow behavior, and no silent loss of an admitted
  identified participant.
- **Moderation:** identity-independent moderation of aliases, avatars, messages,
  and visual effects, with appeal, audit, suspension, and emergency-disable
  capabilities.
- **Consent and privacy:** purpose-specific consent records, access controls,
  minimization, retention schedules, clear provider sharing, and source-specific
  labels.
- **Deletion and revocation:** self-service or documented requests that stop
  future collection, remove the live representation, and delete or anonymize
  retained data according to verified obligations.
- **Secure renderer delivery:** authenticated and authorized event publishing,
  integrity protection, replay/duplication defenses, ordering or versioning,
  least-privilege renderer credentials, audit events, and explicit fail-closed
  behavior.

## Data flow

```text
Original music track or live mix
        |
        +-- tempo/energy/onset analysis --> dance motion and staging
        |
        +-- broadcast audio -------------> YouTube video/audio distribution

Portal identity and consent
        |
        +-- avatar selection and paid/free interaction validation
        |
        +-- heartbeat and explicit lifecycle state
        |
        +-- moderation, queue, and capacity controls
        |
        +-- secure authenticated event delivery --> renderer portal-avatar state

YouTube aggregate concurrent count
        +-- disclosed count-to-crowd policy ------> anonymous/generated dancers

YouTube live chat (secondary)
        +-- allowlist, scope, rate, and moderation -> public response or bridge handoff
        +-- explicit portal link lookup -----------> portal-scoped interaction
        +-- one-time activation code handoff ------> participant-controlled portal opt-in
        +-- policy and privacy filter -------------> recent-activity interaction

portal-scoped command request
        +-- link, consent, scope, duplicate, queue, and moderation controls
        +-- secure authenticated event delivery ---> renderer interaction state

anonymous dancers + portal avatars + optional chat activity + floor
        +-- placement and frame-all solver ------> live 2D-isometric MVP render
```

The portal is authoritative for per-user identity and lifecycle. The renderer
must reject unsigned, unauthorized, malformed, stale, duplicate, revoked, or
over-capacity portal events. Transport outage or service interruption must
produce an honest disconnected/degraded state; it must not synthesize presence.
The command bridge must preserve this boundary: a public chat request can produce
a response or safe global effect, but cannot bypass portal authorization to
create or mutate identified presence.

## Rendering direction and MVP model

### Visual baseline and superseded scope

The original, still-relevant creative goal was a real-time stage visualization,
initially conceived in 3D, with unique viewer characters on and around the
dance floor. The camera must widen to keep the displayed population in frame,
and movement must match the music. A later user proposal preferred a **2D
isometric MVP** to validate the audience, community, and revenue assumptions
before undertaking 3D. That preference now supersedes 3D as the immediate
rendering baseline; it does not erase the original 3D intent or close the
future migration option.

The proposed 2D implementation should evaluate sprite or cel animation, depth
sorting, draw-call batching or instancing, unique palettes and accessories,
beat synchronization, dynamic camera zoom, portal/chat effects, and measured
high-crowd capacity. These are implementation proposals and test dimensions,
not claims that a particular renderer, engine, or performance target has been
selected.

### Population and rendering rules

- **Anonymous baseline:** count-driven dancers are approximate visualizations,
  not named, trackable, or one-to-one representations. Their number may lag, be
  sampled, capped, or omitted under a disclosed policy.
- **Portal-identified dancers:** each admitted portal session has a unique
  selected or assigned avatar and a lifecycle sourced from portal events.
  Disconnect and leave state are distinct where the transport can establish
  them; unexplained loss becomes a timeout, not a claimed voluntary leave.
- **Secondary chat activity:** a chat avatar or trigger means the public actor
  was recently active in YouTube chat. Missing messages are not departure, and
  chat identity is never merged with portal identity without a separate
  explicit, verified linking action.
- **Framing:** calculate enclosing bounds for the floor and all admitted
  characters, then select camera distance and field of view with safe margins.
  Smoothing must not crop a character.
- **Placement:** use deterministic session-local positions, readable floor
  boundaries, and configured rings or zones. Portal admissions and anonymous
  crowd capacity must be reconciled without silently dropping an identified
  participant.
- **Music matching:** derive beat, tempo, sections, and energy from the same
  program audio used for broadcast.

## Provisional production hardware baseline

The hardware discussion is a **provisional benchmark baseline**, not a
confirmed purchase decision:

| Area | Working minimum to benchmark for 1080p30 MVP around 50 agents |
| --- | --- |
| Production/render host | Modern 6-core/12-thread CPU, 32 GB RAM, dedicated GPU with 8 GB+ VRAM, and 1 TB NVMe |
| Audio | USB audio interface |
| Network | Wired Ethernet with at least 15 Mbps upload, preferably 20+ Mbps |
| Separate portal host | 2 vCPU, 4 GB RAM, 40 GB storage |
| Rehearsal gate | Continuous 60-minute run with no dropped frames, audio fault, disconnect, or unsafe headroom; retain spare CPU/GPU/thermal/network capacity |

The separate portal host keeps the authoritative interaction and presence
service away from the render/encode host. Exact CPU, GPU, encoder, VM, hosting
region, bitrate, and stream-stability choices require load and failure tests.

A Tesla P4 may be possible as a headless encoder or secondary accelerator, but
it is **only conditionally possible and needs a benchmark**. It is risky as the
sole GPU unless testing proves compatibility because it has passive cooling, no
display outputs, older Pascal capabilities, and server-driver constraints.
Failure to meet rendering, compatibility, temperature, encode, or headroom
requirements rules it out; a benchmark success is not a blanket hardware
endorsement.

## Interaction, queue, moderation, and capacity

Portal policy must define:

- which interactions are free, paid, rate-limited, event-limited, or time-limited;
- maximum concurrent effects, queue depth, wait time, cancellation, and retry
  behavior;
- moderation states before admission, during an effect, and after review;
- admission priority without hidden or discriminatory outcomes;
- renderer, network, moderation, and operator capacity thresholds;
- degradation under overload, including an explicit queue or unavailable state
  rather than false fulfillment;
- fulfillment, failure, refund, and support treatment for paid interactions; and
- whether an interaction is anonymous to the broadcast, tied to an alias, or
  displayed with another consented portal profile element.

For chat-originated interactions, publish command scope and an allowlisted
parameter/response surface. Command admission must be deterministic and
idempotent under retries, reconnects, duplicate delivery, or repeated votes.
Cooldowns and global rates are independent controls; neither may be bypassed by
account or avatar linking. Queues expose position or a bounded wait expectation
where practical, expire predictably, and never mutate the scene after failure,
cancellation, revocation, or emergency disable. Operators need a narrow
moderation reason, failure code, report path, and per-command-family kill switch.

## Monetization hypothesis

The portal may own first-party commercial relationships where valid:

| Offer | Potential role | Validation boundary |
| --- | --- | --- |
| Memberships | Recurring portal or community relationship | Benefits, eligibility, churn, support, terms, and policy |
| Cosmetic interactions | Bounded paid visual effects or presentation | Price, result, duration, moderation, capacity, refunds, and no unfair priority |
| Premium visual cosmetics | Premium colors/effects, member avatar, supporter acknowledgment, reserved themed area, or commissioned avatar/scene | Later decision; explicit entitlement, eligibility, availability, fulfillment, moderation, and no competitive advantage |
| Digital purchases | Original music, stems, or rights-clear digital goods | Rights, delivery, tax, privacy, support, and refund terms |
| Event tickets | Access to portal-enabled events or reserved experiences | Admission rules, capacity, payment, cancellation, transfer, and refund policy |
| First-party audience analytics | Consent-based aggregate operational insight | Explicit purpose, minimization, retention, opt-out/deletion, and no hidden profiling |

Platform revenue, voluntary support, music licensing, merchandise, sponsorships,
commissions, and B2B events remain separate validation options. Paid interactions
must be transparent, cosmetic, bounded, non-random, free of gambling or loot-box
mechanics, and must not change competitive access or identity classification.

Before launch, validate which identity, streaming, commerce, moderation,
analytics, and event-ticket providers are used; the responsibility of each
provider; platform and local policies; payment processing and chargeback rules;
refund and cancellation obligations; tax collection/remittance; consumer
disclosures; data residency; and termination/export behavior. The portal should
not imply that a payment proves viewing or creates consent for presence.

### Commercial data boundaries

Keep commerce/customer records separate from portal presence, YouTube chat,
moderation, and aggregate audience data. Do not merge them for targeting,
personality profiling, or silent identification. Retain only the transaction,
consent, support, fraud-prevention, accounting, and tax records required for the
selected provider and legal obligations. Document provider purpose, access,
retention, export, deletion, and dispute limits.

### MVP validation metrics

Track definitions, windows, denominators, sources, and limitations for:

- average/peak YouTube viewers and viewer-hours;
- portal unique opted-in sessions, joins, leaves, disconnects, and active time;
- queue waits, capacity rejections, reconnects, moderation volume, and failures;
- interactions attempted, fulfilled, failed, moderated, and refunded;
- commands received, recognized, scoped, deduplicated, cooldown/global-rate
  limited, queued, fulfilled, failed, disabled, and reported by command;
- `!join` links started, portal activations completed, explicit links completed,
  opt-outs, expiry, and abandonment, without treating either chat use or payment
  as presence;
- command response and queue latency, duplicate-delivery rate, global-effect
  saturation, moderation intervention rate, and emergency-disable use;
- supporter or purchase conversion, revenue per 1,000 viewer-hours, ARPPU,
  membership churn, and ticket fulfillment;
- moderation load, production cost per stream-hour, fees, rights, fulfillment,
  refunds, support, and gross margin.

Aggregate audience analytics and portal analytics must retain separate labels and
must not be treated as a one-to-one physical audience census.

## Later multistreaming strategy

Multistreaming is a future-capable strategy, not an MVP dependency. A later
restreaming or multi-output design must account for multiplied upload demand,
source labels, no cross-platform viewer deduplication, normalized platform chat
adapters, and per-platform monetization, policy, music-rights, and exclusivity
checks. Each destination should fail independently so one platform does not
terminate the canonical stream or another destination.

The portal remains the canonical interactive identity/presence authority across
platforms. Platform-specific display names, chat identifiers, or audience counts
must not be merged into one claimed person or exact audience census. The
recommended launch remains **YouTube plus the required portal only**; any
additional destination follows a separate platform and operational validation.

## Privacy, security, and retention

- Collect the least data needed for the selected portal and renderer behavior.
  Do not infer, harvest, sell, fingerprint, scrape, or publish location, offline
  state, watch history, sensitive attributes, or silent YouTube presence.
- Use purpose-specific, informed opt-in. Account deletion or consent revocation
  must stop live participation and future collection; hiding an avatar alone is
  not revocation.
- Define separate retention schedules for portal sessions, consent records,
  moderation, analytics, commerce, and support. Prefer ephemeral presence state
  and purge it after the event unless a documented obligation requires longer.
- Provide accessible privacy, cookie/device, sharing, retention, deletion,
  revocation, consent, and complaint notices. Explain that portal and YouTube
  data are separate and what happens if the user reconnects or reconsents.
- Never store YouTube credentials in the repository or client. Protect secrets
  in approved provider mechanisms, keep them out of logs, and scope renderer
  delivery credentials to minimum required operations.
- Encrypt portal-to-renderer traffic, authenticate event producers and
  consumers, validate event schemas and state transitions, prevent replay, and
  audit privileged actions.
- If YouTube API data is used, maintain applicable developer-policy compliance.
  The YouTube policies include deletion requirements when requested or
  authorization cannot be verified and time limits for stored API resource
  metadata; verify current requirements before launch.

Chat command processing must minimize raw chat and author data, scope any link
token to one portal flow, expire it after a bounded window, and avoid including
raw tokens or private portal profile data in chat replies or logs. A chat
moderation action does not automatically become a portal identity action; a
portal action does not imply the person controls every similarly named chat
author.

## Acceptance criteria

1. Original-music audio reaches YouTube without unintended clipping, drift, or
   silence, and drives the animation from the same production timeline.
2. The external portal is the mandatory, first-class entry point for reliable
   per-user identity, presence, and identified interactions.
3. The portal supports account/profile sign-in or a clearly scoped guest
   identity; no viewing, chat, purchase, or aggregate-count action silently
   creates one.
4. Informed opt-in, avatar selection/assignment, alias/privacy choices, and
   unique session identity are complete before a portal avatar becomes visible.
5. Heartbeats and explicit join, leave, disconnect, reconnect, timeout, and
   revocation events reach the renderer securely and produce honest state.
6. Queue, moderation, capacity, rate limits, and overload/failure behavior are
   defined and tested; admitted identified avatars are not silently dropped.
7. Free and paid interactions are bounded, disclosed, moderated, idempotent
   where required, and have tested fulfillment, failure, cancellation/refund,
   and abuse controls.
8. The renderer accepts only authorized, valid portal events and rejects stale,
   duplicate, replayed, revoked, malformed, or over-capacity state.
9. The anonymous crowd is driven by an adjustable, disclosed YouTube aggregate
   estimate; it never claims identity, exact presence, join/leave history, or
   one-to-one physical attendance.
10. Portal-identified/opt-in dancers, anonymous YouTube-only estimate dancers,
    and secondary chat activity have distinct persistent labels and diagnostics.
11. YouTube live chat may be used only as a secondary, separately labeled
    interaction source; inactivity is never treated as YouTube viewer departure.
12. All active characters remain inside the camera-safe render area during
    additions, removals, camera motion, and capacity changes.
13. Consent, revocation, deletion, access, sharing, retention, and provider
    boundaries are tested before real public participant data is collected.
14. A commercial pilot validates provider, policy, payment, refund, tax,
    entitlement, support, and accounting boundaries before processing sales.
15. Load and failure rehearsal covers portal outage, network partition, replay,
    duplicate delivery, stale count, invalid/ended chat, audio loss, encoder
    overload, renderer capacity, moderation action, privacy deletion, command
    storms, bot or renderer disconnect, and command emergency disable.
16. Revenue review reports costs, fees, refunds, moderation, fulfillment, rights,
    support, and production time; no gross-receipt result is generalized into a
    revenue claim.
17. The MVP exposes exactly the approved unlinked commands `!join`, `!help`,
    `!now`, `!next`, `!vote`, `!rules`, `!privacy`, and `!report`, plus the
    portal-linked set only after explicit opt-in and verified linking.
18. `!join` returns only a portal URL or expiring one-time activation code until
    the participant finishes portal identity, consent, and linking; no chat event
    silently creates or links an account, avatar, or presence.
19. Chat author identity remains chat-scoped and is never presented or measured
    as portal identity or presence. Portal silence and chat silence are not
    interpreted as departure.
20. Safe global lighting/effects, voting, encore, moderated track requests, BPM,
    and credits are scoped, allowlisted, capacity-bounded, moderated, and
    independently disableable; unsafe or arbitrary payloads are rejected.
21. Portal-linked `!dance`, `!avatar`, `!color`, `!effect`, `!move`, `!photo`,
    and `!leave` revalidate the linked session, consent, command scope, and
    current availability at fulfillment time.
22. Per-author/global rate limits, cooldowns, duplicate/idempotency protection,
    queues, moderation, expiry, failure states, mobile one-line responses, and
    emergency disable are verified under normal, replay, burst, and outage cases.
23. Paid command eligibility, if introduced later, discloses the exact cosmetic,
    price, duration, availability, moderation, refund/failure behavior, and
    non-transferable scope; no random outcome, gambling, loot box, unfair
    priority, competitive advantage, or pay-to-win benefit is possible.

## Risk register

| Risk | Required treatment |
| --- | --- |
| YouTube limitations are mistaken for portal authority | Describe YouTube as distribution/aggregate source and portal as identified presence source in persistent UI and policy copy. |
| Chat becomes a shadow presence system | Keep all identified lifecycle authority in the portal; label chat as recent activity or an explicitly scoped interaction bridge. |
| `!join` silently creates identity | Require a participant-controlled URL or expiring activation flow; prove that no portal state changes before consent and verified linking. |
| Chat author is confused with portal participant | Store and label source identifiers separately; allow linking only through explicit verified portal action. |
| Command spam or replay duplicates effects | Apply per-author/global controls, allowlists, idempotency keys, bounded queues, expiry, and replay rejection. |
| A command falsely reports fulfillment | Use explicit states and availability checks; return short failure, moderation, queue, or disabled responses rather than success-shaped fallbacks. |
| Linked chat enables unauthorized avatar control | Revalidate portal link, consent, session, command scope, freshness, and renderer capacity before each mutation. |
| Paid cosmetics create gambling or unfair access | Permit only disclosed, deterministic cosmetics with no randomized reward, identity sale, competitive advantage, pay-to-win, or guaranteed admission. |
| Bot or moderation failure removes a portal participant | Keep portal lifecycle independent from chat availability; never infer departure from chat silence or command failure. |
| Anonymous dancers are read as real people | Clearly label an estimate; disclose sampling, cap, staleness, and omission. |
| Portal identity or consent is bypassed | Require authenticated/scoped session, affirmative consent, state validation, and deny-by-default rendering. |
| Heartbeats create false certainty | Publish heartbeat and timeout semantics; distinguish timeout from explicit leave. |
| Event delivery is forged or replayed | Authenticate producers, protect integrity, validate schemas and transitions, enforce freshness/idempotency, and audit. |
| Capacity drops admitted people | Queue before admission, reject honestly, monitor capacity, and define graceful degradation. |
| Paid interactions become gambling or unfair control | Use bounded, non-random cosmetics; disclose price and effect; prohibit loot boxes, pay-to-win, and control of others. |
| Payments imply presence or consent | Keep commerce separate and require an independent portal presence opt-in. |
| Portal and YouTube identities are conflated | Keep source identifiers and labels separate; permit linking only through explicit verified consent. |
| Revocation continues hidden processing | Stop collection/event delivery and execute deletion or documented anonymization, not avatar-only hiding. |
| Provider or tax assumptions are wrong | Validate each provider, policy, jurisdiction, payment, refund, chargeback, tax, and data boundary before launch. |
| Personal data leaks through analytics or logs | Minimize fields, aggregate appropriately, redact identifiers, enforce access controls, and bound retention. |
| Moderation or abuse overwhelms the event | Rate-limit, queue, pre-approve or disable effects, provide emergency controls, and measure operator load. |
| Render/audio synchronization fails | Use a shared production clock, confidence/fallback states, and encoded-output tests. |
| Music, motion, or character assets violate rights | Clear repertoire, models, textures, motion data, and performer releases. |

## Open questions

1. Which portal identity providers and guest controls meet the security,
   privacy, conversion, and accessibility requirements?
2. What is the unique-avatar inventory and selection/assignment rule, including
   conflicts, aliases, accessibility, and profile image handling?
3. What heartbeat interval, stale threshold, reconnect grace period, and timeout
   transition are appropriate?
4. Which portal event transport, ordering/version strategy, replay protection,
   and renderer authorization boundary fit the measured latency and availability?
5. Which concrete renderer outcomes and parameters behind the confirmed command
   catalogue are safe, bounded, supportable, and meaningful at the first
   capacity target?
6. What renderer character budget, queue depth, admission rule, LOD policy,
   overflow visual, and emergency-disable thresholds must be tested?
7. Which public YouTube chat events and command reply channel qualify for
   secondary activity, and how long may a recent-chat state remain?
8. Which count-to-crowd sampling, cap, smoothing, staleness, and omission policy
   best balances honesty, effect, and cost?
9. Which identity, commerce, tax, fraud, moderation, analytics, hosting, and
   event-ticket providers are acceptable, with what policy and refund boundaries?
10. Which membership benefits, digital products, or event tickets form the first
    controlled commercial pilot?
11. How are consent, deletion, revocation, export, retention, and jurisdictional
    obligations implemented and evidenced?
12. Which 2D-isometric renderer, audio-analysis library, encoder, stream format,
    production hardware, monitoring, operator model, and eventual 3D migration
    seam fit the target load?
13. What target duration, cadence, audience, resolution, frame rate, latency,
    budget, and staffing model define a launch rehearsal?
14. Which MVP commands are available per stream phase, and what exact one-line
    copy distinguishes linked, unlinked, queued, unavailable, disabled,
    moderated, and failed states?
15. What per-author/global command rates, cooldowns, argument allowlists, queue
    depths, expiry times, and global-effect budgets fit measured capacity?
16. What secure, expiring one-time activation and explicit portal-link flow
    provides clear revocation without creating identity from chat alone?
17. Which report categories, moderator actions, audit retention, appeal path, and
    emergency-disable authority are supportable during a live event?
18. Which later paid cosmetic, if any, is the smallest transparent pilot, and how
    will price, entitlement, fulfillment, failure, refund, and non-competitive
    boundaries be communicated?
19. Does the provisional 1080p30/roughly-50-agent hardware baseline pass the
    60-minute no-drops/headroom rehearsal, and is Tesla P4 suitable for any
    specific encoder or secondary role?
20. Which platform would qualify for a later multistream, what rights/policy/
    monetization checks apply, and can its failure remain isolated?

## Official sources

### YouTube API data

- [YouTube Data API `videos` resource](https://developers.google.com/youtube/data/reference/rest/v3/videos)
- [YouTube Data API `liveBroadcasts` resource](https://developers.google.com/youtube/data/reference/rest/v3/liveBroadcasts)
- [YouTube Data API `liveChatMessages` resource](https://developers.google.com/youtube/data/reference/rest/v3/liveChatMessages)
- [YouTube Data API `liveChatMessages.list`](https://developers.google.com/youtube/data/reference/rest/v3/liveChatMessages/list)

### Analytics and Studio behavior

- [YouTube Analytics metrics](https://developers.google.com/youtube/analytics/metrics)
- [YouTube Analytics channel reports](https://developers.google.com/youtube/analytics/channel_reports)
- [Live-stream metrics in Live Control Room and Studio](https://support.google.com/youtube/answer/2853833)
- [Live-stream concurrent-viewer and chat reports](https://support.google.com/youtube/answer/9314356)
- [Audience-retention reports](https://support.google.com/youtube/answer/9314415)
- [YouTube Analytics data model and 48–72-hour latency](https://developers.google.com/youtube/analytics/data_model)
- [Unique-viewer estimates and co-viewing distinction](https://support.google.com/youtube/answer/7577916)
- [Limited data, realtime estimates, and 48–72-hour stabilization](https://support.google.com/youtube/answer/9101241)

### Privacy and API policy obligations

- [YouTube API Services Developer Policies](https://developers.google.com/youtube/terms/developer-policies)
- [Guide to complying with YouTube Developer Policies](https://developers.google.com/youtube/terms/developer-policies-guide)

## What is next

Use [MVPPlan.md](./MVPPlan.md) as the executable plan and gate checklist.

Launch recommendation: begin with the unlinked MVP commands and safe global
interactions in a private rehearsal, while keeping all identified presence in the
portal. Add `!join` as a URL/one-time-code handoff first; enable portal-linked
commands only after explicit opt-in, verified linking, rate/duplicate controls,
queueing, moderation, failure responses, and emergency disable pass rehearsal.
Do not launch paid cosmetics in the first pilot; select at most one later only
after the free command path, policy boundaries, support cost, and full commercial
review are proven.

Define portal and renderer contracts, select candidate providers, and run private
contract/security/load spikes. Validate consent, identity, heartbeat, queue,
moderation, secure event delivery, command storms, duplicate delivery, source
labels, mobile replies, and camera/placement before testing with participant
data. Then rehearse the commercial and operational boundaries with no public
claim of exact YouTube presence.

## User decisions

- ✅ **RESOLVED — Original creative concept:** stream original music and show
  unique real-time dancing characters on and around a floor, with all active
  characters kept in frame and movement synchronized to the music. The stage was
  initially envisioned in 3D.
  > *Resume:* preserve the synchronized, all-in-frame objective while using the
  > preferred 2D-isometric MVP presentation.
- ✅ **RESOLVED — Preferred MVP presentation:** 2D isometric supersedes 3D as
  the immediate baseline so audience, community, and revenue can be validated;
  3D remains a future migration option.
  > *Resume:* initial renderer decisions target 2D, not a real-time 3D launch.
- ✅ **RESOLVED — Required portal:** an external portal is mandatory and is the
  first-class identity, interaction, consent, and presence system.
  > *Resume:* identified participation cannot be implemented as a YouTube-only
  > feature.
- ✅ **RESOLVED — YouTube role:** YouTube supplies video/audio distribution,
  aggregate concurrent-audience estimates, and optional secondary chat
  interaction; it does not supply reliable per-user presence.
  > *Resume:* use YouTube for delivery, anonymous aggregate visualization, and
  > possible secondary chat activity.
- ✅ **RESOLVED — Source separation:** anonymous YouTube-count-driven dancers
  remain separate from portal-identified/opt-in dancers.
  > *Resume:* labels, storage, diagnostics, and metrics keep the populations
  > distinct.
- ✅ **RESOLVED — Portal scope:** include account/profile sign-in or guest
  identity, opt-in, avatar assignment, heartbeat, lifecycle state, bounded
  interactions, queue/moderation/capacity, consent/privacy, deletion/revocation,
  and secure renderer events.
  > *Resume:* these responsibilities are required before public participation.
- ✅ **RESOLVED — Chat command bridge:** chat is a secondary interaction layer
  and YouTube-to-portal bridge. The MVP command, linked-command, global-interaction,
  and processing boundaries are defined above; none supersede portal identity,
  consent, or presence authority.
  > *Resume:* commands improve access and interaction but never replace the
  > required portal or infer presence from chat activity.
- ✅ **RESOLVED — Revenue objective:** revenue is a validation hypothesis. The
  portal may own memberships, cosmetic interactions, digital purchases, event
  tickets, and first-party audience analytics after provider/policy/payment/
  refund/tax boundaries are validated.
  > *Resume:* validate provider and policy responsibilities and measure full
  > cost before making a commercial claim.

## Complete chronology and resume checkpoints

This sequence preserves earlier decisions rather than replacing them:

1. Stream the user's original music on YouTube.
2. Add a real-time stage, initially envisioned as 3D, with unique characters on
   and around a dance floor, all-in-frame camera widening, and music-matched
   dancing.
3. Respect official YouTube limits: use aggregate concurrent estimates only for
   anonymous count-driven dancers, and use the portal for identified avatars.
4. Make revenue an explicit validation objective; keep monetization forms and
   any paid MVP offer unconfirmed until boundaries and costs are tested.
5. Require the external portal as authoritative identity, consent, presence,
   interaction, moderation, capacity, and commerce infrastructure.
6. Use YouTube chat as a bounded portal bridge with the documented command
   model, never as a substitute presence system.
7. Benchmark a provisional 1080p30/roughly-50-agent hardware baseline and
   60-minute no-drops/headroom rehearsal; treat Tesla P4 as conditional.
8. Prefer 2D isometric for the MVP and retain eventual 3D as a migration option.
9. Keep multistreaming as a future-capable strategy, initially using YouTube
   plus the portal only.
