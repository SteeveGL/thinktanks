# 2027-01-01 — YouTube Music Live Streaming

## Session overview

![UtopikLive concept icon](./assets/utopiklive-logo-clean.png)

This thinktank defines a live performance of the user's original music on
YouTube with a real-time audience scene. The original concept was a 3D stage
with unique characters on and around a dance floor, a widening camera that kept
all characters in frame, and dance motion synchronized to the music.

For the MVP, **2D isometric is now the preferred visual presentation**: it is
the lower-cost way to validate audience, community, and revenue while retaining
the same interaction, staging, and camera goals. The future may migrate to 3D,
but real-time 3D is no longer the immediate baseline.

An **external portal is required** as the first-class system for identified
audience interaction and reliable per-user presence. It owns explicit account or
guest identity, informed opt-in, avatar choice or assignment, heartbeats,
join/leave/disconnect state, bounded free and paid interactions, queues,
moderation, capacity, consent, privacy, deletion, and revocation.

YouTube remains the video/audio distribution service and the source of an
aggregate audience estimate. That aggregate may drive anonymous, count-based
dancers only. It must not be presented as a user roster or exact census.
YouTube live chat may be a secondary interaction source, but it is not the core
presence system and chat activity is not proof that a person remains present.
It can act as a **YouTube-to-portal interaction bridge and secondary interaction
layer**, never as the presence authority or a substitute for the required portal.

The MVP chat surface is `!join`, `!help`, `!now`, `!next`, `!vote`, `!rules`,
`!privacy`, and `!report`. After a separate, explicit portal opt-in and verified
link, `!dance`, `!avatar`, `!color`, `!effect`, `!move`, `!photo`, and `!leave`
may control that linked portal session. `!join` returns a portal URL or one-time
activation code only; it must not silently create or link an account, avatar,
portal identity, or presence. Global audience commands may expose safe,
allowlisted lighting/effects, voting, encore, moderated track requests, BPM, and
credits. Later paid cosmetics may include premium colors/effects, a member avatar,
supporter acknowledgment, a reserved themed area, or a commissioned avatar/scene;
they remain transparent, cosmetic, bounded, non-random, non-competitive, and
without gambling, loot boxes, or pay-to-win.

Chat command handling requires cooldowns, global rates, allowlists, command scope,
idempotency/duplicate protection, queues, moderation, availability and failure
responses, an emergency disable, mobile-friendly one-line replies, and no inference
that silence means departure. Chat author identity remains chat-scoped and is not
portal identity or presence unless the person explicitly opts in and verifies a
link in the portal.

Identified, opt-in portal avatars are therefore distinct from anonymous
YouTube-only estimate dancers. Portal events reach the renderer through a secure,
authorized delivery boundary.

Revenue is an explicit objective and a validation hypothesis. The portal may own
memberships, cosmetic interactions, digital purchases, event tickets, and
first-party audience analytics. Applicable providers, policies, payment,
refund, and tax boundaries must be validated before an offer launches.

The initial distribution scope is **YouTube plus the portal**. Multistreaming is
a feasible later strategy, not an MVP requirement.

## Visual identity

- [Clean UtopikLive icon](./assets/utopiklive-logo-clean.png)
- [Textured UtopikLive icon](./assets/utopiklive-logo-textured.png)

**Status: preferred MVP direction established; design not implemented.**
Renderer implementation, portal stack, identity provider, event transport,
commercial providers, stream cadence, exact hardware, and production runbook
remain to be validated.

## Files

| File | Purpose |
| --- | --- |
| [Summary.md](./Summary.md) | Authoritative audience model, portal responsibilities, data flow, monetization, privacy, decisions, risks, acceptance criteria, and open questions |
| [MVPPlan.md](./MVPPlan.md) | Gated implementation plan from renderer proof through private and public pilots |
| [Thoughts.md](./Thoughts.md) | Raw notes and trade-offs behind the current design |
| [Decisions.md](./Decisions.md) | Chronological user-decision record, proposals, deferred choices, and rejected claims |

The official-source index is in [Summary.md](./Summary.md#official-sources).

## Related sessions

None. Prior sessions are inspiration only and are not inherited as decisions.

[Thinktank session index](../README.md#sessions)
