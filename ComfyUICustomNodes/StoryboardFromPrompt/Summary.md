# Summary — Storyboard From Prompt

*Single source of truth for this proposed custom-node concept. No user decisions have been recorded.*

## Scope

Explore a prompt-driven storyboard stage for ComfyUI: generate a set of still images, inspect and refine the images and prompt, then proceed to video clips. This records the user's proposed use case, not an approved implementation plan. No node design, supported ComfyUI version, model, package approach, or video handoff has been selected.

## Proposed use case and confidence

- 🟡 **Storyboard-first prompt iteration:** Generate storyboard stills from a prompt, inspect and iterate on the images and prompt, then potentially proceed to video clips. Better narrative control and earlier, more isolated troubleshooting are goals to evaluate, not verified outcomes.
- 🟡 **Performance claim unverified:** The supplied estimate of 20–30 static images in the time of one video is not established. Any comparison depends on model, hardware, settings, image/video dimensions, and workflow; it is not a general guarantee.
- **Open workflow:** What the storyboard contains, what users can edit, how frames are selected and represented, and how the storyboard hands off to video generation remain undecided.

## Questions and candidate directions

- **Storyboard content:** What should the user inspect and revise: the prompt, per-frame descriptions, selected images, ordering, or some combination?
- **Video handoff:** How should the storyboard stage relate to video generation? Should it produce a handoff artifact or connect directly to a later workflow? Both are open possibilities, not implementation directives.
- **Evaluation:** What representative model, hardware, settings, and workload would allow a fair test of the expected iteration benefits and render-time comparison?
- **Node boundaries:** What inputs and outputs would be useful for this workflow, and which storyboard choices should remain revisable?
- **ComfyUI contract:** For the selected ComfyUI version, how should the node declare its inputs and outputs, execute, and interact with caching and errors? These API details remain unverified.

## Open questions / what's next

- Which ComfyUI distribution and version should anchor this concept's investigation?
- What should count as a storyboard for the intended workflow?
- Which parts should remain editable before video generation?
- What outcome would the user find useful: a minimal example node, a workflow sketch, or continued exploration?

These questions remain open until the user decides otherwise. The broader shared architecture, compatibility, packaging, testing, and security questions are tracked in the [umbrella summary](../Summary.md).