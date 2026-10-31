# Raw thinking — Custom Nodes in ComfyUI

Chronological notes about shared ComfyUI custom-node context. The distilled shared state lives in [Summary.md](./Summary.md). Questions in this file are prompts for discussion, not instructions to execute. See [Storyboard From Prompt](./StoryboardFromPrompt/Thoughts.md) for the first concept's notes.

## 2026-10-25 — Shared exploration scope

Understand the extension boundary rather than assuming a node is only a Python class. Areas worth exploring across concepts include registration and metadata, the input/output contract, runtime execution, optional frontend behavior, distribution, compatibility, tests, and the trust implications of installing code.

### Broad background

- 🟢 **Solid at a high level:** ComfyUI workflows are composed of connected nodes. This is orientation, not a detailed statement about the runtime contract.
- 🟡 **Needs source/version verification:** Custom nodes commonly involve Python-side registration conventions; frontend extensions may be relevant for UI behavior beyond the backend node definition. Confirm current names, files, and supported APIs before writing an example.

No external documentation or source was consulted for this initial seed, so detailed API claims remain open.

## Shared questions to carry forward

- Where does the target ComfyUI version discover custom-node packages, and what must a package expose to register nodes?
- How do input and output declarations map to values at execution time?
- What execution rules govern ordering, caching, repeated runs, failures, and side effects?
- What is the boundary between backend node functionality and frontend extensions, and how is compatibility managed?
- What packaging and installation patterns are supported, and how should dependencies be handled?
- Which ComfyUI/Python versions and installation variants materially affect compatibility?
- Which tests can run without launching the full application, and which behaviors need integration or UI testing?
- How should authors communicate the security impact of code that runs with the user's local permissions?

These are shared investigation prompts, not approved tasks or decisions.
