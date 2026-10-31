# Summary — Custom Nodes in ComfyUI

*Single source of truth for shared ComfyUI context. This is exploratory; no user decisions have been recorded.*

## Scope

Explore custom-node architecture and authoring in ComfyUI. Keep shared questions about registration, inputs and outputs, execution, frontend extensions, packaging, compatibility, testing, and security here. Node-specific ideas are kept in their own subfolders.

The first concept is [Storyboard From Prompt](./StoryboardFromPrompt/Summary.md). It proposes prompt-driven storyboard stills before video generation; its workflow, performance expectations, and implementation details remain open. This link records the organization of the exploration, not approval of the concept.

## Background and confidence

- 🟢 **Solid, broad orientation:** ComfyUI presents workflows as connected nodes. This does not establish the exact authoring or runtime contract for a custom node.
- 🟡 **To verify against the intended ComfyUI version:** Custom-node packages appear to rely on Python-side registration conventions, and some extensions may include frontend code. Exact entry points, schemas, and frontend APIs may change; none have been confirmed for this session.

These labels describe confidence in background statements only. Candidate directions below are questions, not decisions. Technical details that depend on ComfyUI's current APIs or version must be verified before being presented as fact.

## Shared questions

- **Target environment:** Which ComfyUI distribution and version should anchor the investigation?
- **Registration:** What package layout and registration mechanism does the target version support? What metadata or display-name conventions are required or optional?
- **Inputs and outputs:** How are input types, required and optional inputs, defaults, output types, and multiple outputs declared? Which values are validated, and when?
- **Execution:** What does a node's execution method receive and return? How do dependency ordering, caching, lazy evaluation, errors, and cancellation behave?
- **Frontend:** Which UI behaviors can be expressed through node metadata, and when is a frontend extension needed? What extension APIs and compatibility constraints apply?
- **Packaging:** What is the expected installable package structure? How should dependencies, installation instructions, and upgrades be handled across common installation methods?
- **Compatibility:** Which ComfyUI and Python versions should an example target? How are breaking changes and optional dependencies detected or communicated?
- **Testing:** What is the smallest reliable test setup for registration, input/output contracts, execution, and any frontend behavior? Can core logic be tested independently of a running ComfyUI instance?
- **Security:** What risks arise from installing and executing third-party node code? What should authors disclose about network access, filesystem access, subprocesses, credentials, and dependency provenance?

## Open questions / what's next

- Should the shared investigation trace registration through execution first, or map the frontend extension boundary first?
- Is the intended shared outcome a minimal example, an architecture guide, or a compatibility/security checklist?
- What level of security review and testing is appropriate for the intended audience?

Questions remain open until the user decides otherwise. See [Storyboard From Prompt](./StoryboardFromPrompt/Summary.md) for the concept-specific summary and questions.
