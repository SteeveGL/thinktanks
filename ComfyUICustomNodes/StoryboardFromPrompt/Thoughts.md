# Raw thinking — Storyboard From Prompt

Chronological notes for the proposed storyboard concept. The distilled state lives in [Summary.md](./Summary.md). Questions and candidate directions are prompts for discussion, not instructions to execute.

## 2026-10-25 — Proposed first use case

The user's first custom-node idea is to generate a storyboard from a prompt: create a small set of still images, inspect and iterate on them, and adjust the prompt before generating video clips. The intent is to reduce expensive repeated video renders while shaping the visual narrative. This is a proposed use case, not an implementation decision.

- 🟡 **Expected benefit, not yet validated:** Still-image previews may make prompt and narrative iteration cheaper and easier to inspect than repeatedly rendering video. The supplied estimate that 20–30 still images could be generated in the time of one video is unverified and depends on models, hardware, settings, and workflow; do not treat it as a general performance guarantee.
- 🟡 **Potential workflow benefit, not yet validated:** Reviewing frames before video generation may help expose prompt or visual issues earlier and make troubleshooting more isolated. The actual benefit depends on how the storyboard and later video stages are connected.

Implementation choices remain open, including what constitutes a storyboard, how many or which frames to generate, how the prompt and frame descriptions relate, what node boundaries or outputs are useful, and how a selected storyboard would feed video generation. Do not assume a particular layout, model, API, or workflow yet.

### Questions to carry forward

- What should the user be able to inspect and revise during storyboard iteration: prompt only, per-frame descriptions, selected images, ordering, or some combination?
- How should the storyboard stage relate to video generation, and should it produce a handoff artifact or connect directly to a later workflow? This is an open question, not a directive to implement either approach.
- What workload and environment would be needed to test the claimed still-image/video render-time comparison fairly?
- Which ComfyUI distribution and version should anchor the investigation?

### Candidate direction, not a decision

A useful eventual learning path might start with the storyboard's desired inputs and outputs, then verify the relevant ComfyUI execution and caching behavior, and only then consider any frontend extension. This is an untested way to organize the investigation, not a user-approved plan.