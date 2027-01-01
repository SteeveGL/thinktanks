# Decisions — YouTube Music Live Streaming

*A focused record of confirmed direction, open proposals, and deferred choices.
Only user decisions are marked resolved.*

## Chronology and resume record

1. **Original livestream goal — confirmed.** Stream the user's original music on
   YouTube with a real-time audience visualization.
2. **Original stage concept — confirmed, then narrowed for MVP.** The initial
   vision was 3D: unique viewer characters on and around a dance floor, all kept
   in frame by a widening camera, dancing in time with the music.
3. **Source model — confirmed.** Official YouTube limits make the platform a
   distribution and aggregate-count source, not a reliable individual-viewer
   roster. Aggregate concurrent counts may drive anonymous dancers; separately
   consented portal sessions identify avatars.
4. **Revenue — objective confirmed; exact offer unconfirmed.** Revenue
   generation is part of the goal. Portal memberships, cosmetics, digital
   purchases, tickets, first-party analytics, and other monetization routes are
   hypotheses or later options, not an approved commercial MVP.
5. **External portal — confirmed requirement.** It is authoritative for
   identified identity, consent, presence, lifecycle, interaction, moderation,
   capacity, and commerce.
6. **Chat bridge — confirmed.** YouTube chat is a secondary interaction layer
   and portal handoff, never the presence authority. The command catalogue and
   safety contract below are retained in full.
7. **Hardware — provisional discussion only.** A 1080p30/roughly-50-agent
   benchmark baseline, separate portal host, 60-minute rehearsal, and Tesla P4
   caveats are documented below; exact hardware is not endorsed as a purchase.
8. **MVP visual style — preferred direction changed.** 2D isometric is now
   preferred to validate audience, community, and revenue. This supersedes 3D
   as the immediate baseline while retaining 3D as a future migration option.
9. **Multistreaming — future-capable, not MVP.** A later multi-output design is
   feasible, but initial scope remains YouTube plus the portal.

## Confirmed by the user

- ✅ **RESOLVED — Original creative concept:** stream the user's original music
  with a real-time animated stage, initially conceived in 3D. Unique characters
  dance on and around a floor, all active characters stay in frame as the
  camera widens, and movement matches the music.
  > *Resume:* these goals remain; the preferred MVP renderer is now 2D
  > isometric rather than the original 3D presentation.

- ✅ **RESOLVED — Preferred 2D-isometric MVP:** the first implementation should
  use a 2D-isometric presentation to validate audience, community, and revenue
  before pursuing a 3D migration.
  > *Resume:* 3D remains a future option, not the immediate implementation
  > baseline.

- ✅ **RESOLVED — Required external portal:** an external portal is required.
  It is the first-class interaction and reliable per-user presence system, not
  an optional enhancement.
  > *Resume:* portal identity and lifecycle are mandatory for identified
  > participation.

- ✅ **RESOLVED — Portal responsibilities:** the portal owns account/profile
  sign-in or guest identity, informed opt-in, unique avatar selection or
  assignment, real-time heartbeat, join/leave/disconnect state, bounded paid
  and free interactions, queue/moderation/capacity, consent/privacy, deletion
  and revocation, and secure event delivery to the renderer.
  > *Resume:* these responsibilities form the portal's minimum product and
  > operating contract.

- ✅ **RESOLVED — YouTube's role:** YouTube remains the video/audio distribution
  service and aggregate audience source. It is not the identified-presence
  authority or one-to-one viewer roster.
  > *Resume:* use YouTube for distribution and aggregate evidence, not reliable
  > per-user presence.

- ✅ **RESOLVED — Anonymous/generated crowd:** YouTube's aggregate concurrent
  audience estimate may drive anonymous, count-based dancers. The mapping is an
  adjustable estimate, not a physical-person census, identity source, or exact
  join/leave record.
  > *Resume:* keep this crowd anonymous, approximate, and visibly separate.

- ✅ **RESOLVED — Separate identified population:** portal-identified/opt-in
  dancers are distinct from anonymous YouTube-only estimate dancers and must be
  visibly and operationally labeled as a different source.
  > *Resume:* never present the two populations as an exact combined census.

- ✅ **RESOLVED — Secondary chat path:** YouTube live chat may provide secondary
  interactions or recent-chat activity. It is not the core presence system, and
  inactivity is not evidence that a viewer left.
  > *Resume:* chat remains possible but subordinate to portal presence.

- ✅ **RESOLVED — Chat interaction bridge:** chat is a YouTube-to-portal
  interaction bridge and secondary interaction layer, not the presence system.
  The external portal retains identified identity, consent, avatar, and lifecycle
  authority.
  > *Resume:* commands can hand off to or request portal interactions but cannot
  > replace or bypass the required portal.

- ✅ **RESOLVED — Chat command catalogue:** the unlinked MVP is `!join`, `!help`,
  `!now`, `!next`, `!vote`, `!rules`, `!privacy`, and `!report`. After explicit
  portal opt-in and verified linking, `!dance`, `!avatar`, `!color`, `!effect`,
  `!move`, `!photo`, and `!leave` may request linked-session actions. Global
  audience scope may include safe/allowlisted lighting or effects, voting,
  encore, moderated track requests, BPM, and credits.
  > *Resume:* keep public/global commands separate from linked avatar commands.

- ✅ **RESOLVED — Join and identity boundary:** `!join` returns a portal URL or
  one-time activation code only. It must not silently create or link an account,
  avatar, guest session, identity, or presence. A chat author identity is only
  chat-scoped and is not portal identity, a profile match, or presence.
  > *Resume:* activation requires deliberate participant action; no command or
  > naming similarity authorizes a portal link.

- ✅ **RESOLVED — Command safety contract:** commands require cooldowns, global
  rates, allowlists, scope, idempotency/duplicate protection, queues,
  moderation, explicit availability/failure responses, emergency disable, and
  mobile one-line replies. Chat silence never means portal departure.
  > *Resume:* unavailable and failed commands must not return success-shaped
  > outcomes or mutate identified lifecycle by implication.

- ✅ **RESOLVED — Later paid cosmetic possibilities:** premium colors/effects,
  a member avatar, supporter acknowledgment, a reserved themed area, and a
  commissioned avatar/scene may be evaluated later. They must remain
  transparent, cosmetic, bounded, non-random, non-competitive, and free of
  gambling, loot boxes, and pay-to-win.
  > *Resume:* these are deferred commercialization options, not part of the
  > command MVP or a right to presence, identity, priority, or admission.

- ✅ **RESOLVED — Secure renderer boundary:** portal events must be
  authenticated, authorized, validated, protected against replay/duplication,
  and fail closed when credentials, state, consent, or capacity is invalid.
  > *Resume:* portal events cannot reach the scene without passing the secure
  > renderer boundary.

- ✅ **RESOLVED — Revenue objective:** revenue generation is an explicit
  objective, but the model is a validation hypothesis rather than a forecast.
  > *Resume:* evaluate offer-level value and costs rather than promising income.

- ✅ **RESOLVED — Portal monetization:** the portal may own memberships,
  cosmetic interactions, digital purchases, event tickets, and first-party
  audience analytics, subject to explicit consent and commercial boundaries.
  > *Resume:* first-party commerce and analytics may live in the portal after
  > applicable validation.

- ✅ **RESOLVED — Commercial validation:** identity, streaming, moderation,
  commerce, analytics, payment, policy, refund, chargeback, cancellation, and
  tax providers/responsibilities must be validated before launch. No provider
  assumption is treated as settled.
  > *Resume:* do not process or promise an offer before these boundaries are
  > documented and approved.

- ✅ **RESOLVED — Paid-interaction boundaries:** paid interactions must be
  transparent, cosmetic, bounded, non-random, moderation-safe, and free of
  gambling, loot-box, or pay-to-win mechanics. A purchase neither proves
  presence nor creates an avatar without independent opt-in.
  > *Resume:* paid effects remain bounded cosmetics, and purchase is never
  > presence consent.

- ✅ **RESOLVED — Privacy and revocation:** watching, chatting, or paying does
  not consent to portal presence. Revocation and deletion must stop future
  collection and execute the applicable deletion/anonymization process; hiding
  an avatar while retaining active collection is not revocation.
  > *Resume:* stop processing and complete the applicable removal workflow.

- ✅ **RESOLVED — Data separation:** portal presence, portal commerce, YouTube
  chat, moderation, first-party analytics, and aggregate YouTube audience data
  remain purpose- and source-separated unless an explicit consented contract
  permits a narrow link.
  > *Resume:* source and purpose boundaries are the default data-control model.

## Proposed, not decided

### Visual MVP hypotheses

- Sprite or cel animation, depth sorting, draw-call batching/instancing, unique
  palettes and accessories, and a beat-driven animation clock may provide the
  needed 2D-isometric presentation.
- Dynamic camera zoom should satisfy the original all-in-frame objective while
  high-crowd capacity is measured.
- Portal and chat events may create visual effects, but exact effects, limits,
  and admission rules require rehearsal.

### Production hardware hypotheses

- For a 1080p30 target with roughly 50 agents, benchmark a modern 6-core/12-thread
  CPU, 32 GB RAM, dedicated 8 GB+ GPU, 1 TB NVMe, USB audio interface, and wired
  Ethernet with 15 Mbps+ upload (preferably 20+).
- Benchmark a separate portal host around 2 vCPU, 4 GB RAM, and 40 GB storage.
- Require a continuous 60-minute rehearsal with no drops and enough CPU, GPU,
  thermal, audio, storage, and upload headroom before promotion.
- Tesla P4 is conditionally possible as a headless encoder or secondary
  accelerator. Its passive cooling, absent display outputs, Pascal age, and
  server-driver constraints make sole-GPU use risky until explicitly benchmarked.

The exact hardware, vendor, allocation, encoder, and cooling design remain
provisional.

### Later multistreaming hypotheses

- Use restreaming or multi-output only after YouTube-plus-portal MVP validation.
- Account for multiplied upload, source labels, no cross-platform deduplication,
  normalized chat adapters, destination-specific monetization/policy/music/
  exclusivity checks, and isolated destination failures.
- Keep the portal canonical for interactive identity and presence.

- Use one stable portal participant/session key, with mutable display profile
  data stored separately.
- Distinguish voluntary leave from transport disconnect and presence timeout,
  with separate renderer transitions.
- Use account sign-in for durable profiles and a narrowly scoped guest token for
  frictionless event participation, both behind informed opt-in.
- Select or assign avatars from a bounded inventory and show aliases by default
  in a public scene unless the participant chooses a disclosed alternative.
- Queue interactions before renderer admission; reject over-capacity requests
  honestly rather than silently dropping or falsely fulfilling them.
- Use renderer event versioning plus idempotency keys and freshness windows to
  prevent out-of-order or replayed portal state.
- Validate the portal, renderer, and commercial boundaries with private
  rehearsals before any public participant or payment pilot.

These proposals carry no implementation authority until accepted.

## Deferred until requirements are known

- Portal identity provider, guest-session mechanism, stack, hosting, and
  availability target.
- Event transport, event schema, signature or token scheme, encryption,
  versioning, replay window, and audit storage.
- Heartbeat interval, timeout, reconnect grace period, session duration, and
  exact lifecycle transitions.
- Avatar inventory, uniqueness rule, aliases, profile display, assignment
  conflict, and accessibility.
- Concrete effect parameters behind the confirmed command catalogue, rate
  limits, queue policy, priority, moderation states, refund behavior, and effect
  duration.
- Renderer, rig, animation, audio analysis, scene format, production hardware,
  encoder, ingest, monitoring, and stream latency.
- Exact 2D engine/framework, sprite/cel pipeline, depth-sorting/batching strategy,
  visual cap, and 3D migration architecture.
- Final local production and portal-host hardware after 60-minute and overload
  benchmarks.
- Character cap, LOD, placement, camera safe volume, overflow behavior, and
  operator emergency controls.
- Membership benefit, digital product, ticketed event, price, provider, support
  model, and stop criteria.
- Provider, platform, policy, privacy, payment, refund, chargeback, tax,
  consumer-law, data-residency, export, and termination review for the launch
  jurisdiction.
- Stream duration, cadence, target audience, output dimensions, bitrate, frame
  rate, network budget, staffing, and moderation coverage.
- Multistream destination selection, restream provider, routing, upload reserve,
  source labels, normalized adapter contracts, destination rights, and failure
  isolation.

## Rejected

- Treating an external portal as optional.
- Treating YouTube chat, aggregate changes, viewing, or a payment as reliable
  current per-user presence.
- Treating chat commands as the presence system or a substitute for the portal.
- Using `!join`, chat author identity, a purchase, or a name/image match to
  silently create or link a portal account, avatar, or presence.
- Allowing a linked chat command to bypass portal consent, command scope,
  moderation, queue, rate, capacity, freshness, or renderer authorization.
- Interpreting chat silence, command failure, bot disconnect, or invalid chat as
  participant departure.
- Claiming one avatar per exact current YouTube viewer.
- Inferring, scraping, or fingerprinting silent viewers.
- Combining anonymous count-driven dancers and identified portal avatars as one
  undifferentiated population.
- Creating an avatar from a purchase, membership, ticket, chat event, or viewing
  action without separate informed portal consent.
- Hiding an avatar as a substitute for stopping collection and deleting or
  anonymizing data.
- Passing unauthenticated, replayable, or unvalidated events directly to the
  renderer.
- Selling viewer identity, exact-presence claims, personal-data access,
  gambling, randomized purchases, loot boxes, or pay-to-win access.

## What is next

1. Define the portal identity, consent, avatar, lifecycle, interaction, queue,
   moderation, capacity, deletion, and renderer event contracts.
2. Select candidate identity/event/commerce/tax/analytics providers and document
   each boundary for review.
3. Build private verification for secure event delivery, event freshness,
   replay defense, queue/capacity, and renderer failure handling.
4. Define and test source-specific labels for anonymous estimate dancers,
   portal-identified dancers, and secondary chat activity.
5. Rehearse portal and renderer load, including disconnect/timeout and privacy
   deletion, before collecting public participant data.
6. Run a controlled commercial validation only after provider, policy, payment,
   refund, support, and tax obligations are approved.
7. Launch unlinked MVP and safe global commands in private rehearsal first. Add
   portal-linked commands only after opt-in, verified linking, duplicate/rate
   controls, queues, moderation, failure replies, and emergency disable pass.
8. Keep later paid cosmetics outside the first pilot; validate at most one
   bounded, deterministic offer after the non-paid command path is supportable.
