# Thoughts — Linux Desktop Environment

## 2026-10-30 — Initial framing

- The topic could mean selecting among existing environments, tailoring an existing one, or building a new desktop environment. Keep these paths distinct until the goal is clear.
- A useful evaluation should start from workflows and constraints rather than a feature checklist detached from the intended user.
- If the exploration becomes a design exercise, separate user-facing shell behavior from lower-level decisions such as compositor, display protocol, toolkit, and system integration.
- Compatibility and performance claims need a target distribution, hardware profile, and software versions before they can be meaningfully evaluated.
- Accessibility, security, and long-term maintenance belong in the evaluation from the start, not as optional polish.

## Questions to carry forward

- What user and hardware profile should anchor the discussion?
- What would be a useful next artifact: a product brief, requirements outline, or architecture proposal?

## 2026-10-30 — Goal clarified

- The user chose to explore designing and building a new Linux desktop environment.
- The session is not focused on comparing or customizing an existing desktop environment. User needs, constraints, and architecture are still open.

## 2026-10-30 — Audience clarified

- The initial target is general desktop users.
- Anchor workflows are everyday browsing, communication, and personal computing. Specific personas and priority tradeoffs remain open.

## 2026-10-30 — Hardware baseline clarified

- The initial target hardware class is modern desktop and laptop systems.
- GPU and graphics support matter, but no GPU vendor, performance target, minimum specification, or display requirement has been chosen.

## 2026-10-30 — Distribution family clarified

- The Debian/Ubuntu family is the initial target.
- Specific distributions, releases, and packaging approach remain open.

## 2026-10-30 — First distribution clarified

- Ubuntu LTS is the first supported target.
- The exact LTS release will be chosen when implementation timing and compatibility requirements are clearer. Debian stable is outside the initial target.

## 2026-10-30 — Product priorities clarified

- Simplicity, performance, and consistency are the leading priorities.
- Other qualities remain relevant, but are not the top-level tradeoff criteria at this stage.

## 2026-10-30 — Product scope clarified

- The environment should cover the desktop shell and workspaces, compositor and window management, panel/launcher/notifications, settings, and core desktop apps.
- The direction is to build most components in-house while retaining the option to reuse suitable Linux components. Exact subsystem boundaries remain open.

## 2026-10-30 — Evaluation approach clarified

- Evaluate options with compatibility testing, performance benchmarks, security review, and maintenance/ecosystem health.
- User research and accessibility testing were not selected as primary evaluation methods, but are not ruled out.

## 2026-10-30 — Container boundary raised

- The user asked whether the shell can be "containerd"; this may mean running the shell in a container, or using containerd as the runtime.
- `containerd` is a container runtime, not a desktop shell framework. Whether shell components should be containerized, and which host session interfaces they would require, remains open.

## 2026-10-30 — Application process model clarified

- The user specified that `containerd` should manage process execution and launching an app in the desktop environment should create a container instance.
- This resolves the intended app-launch model, but not whether the shell or compositor runs in a container. App packaging, instance lifecycle, isolation, and access to host desktop services remain open.

## 2026-10-30 — Container integration clarified

- Containerized apps should provide a normal desktop experience, including inter-app workflows and GPU acceleration where available.
- Host access should be permission-mediated, with strong isolation by default. The precise capabilities, APIs, and permission UX remain open.

## 2026-10-30 — Crash behavior clarified

- App containers should restart automatically after crashes.
- Restart limits, backoff, user notification, and repeated-crash handling remain open. Normal-exit and persistence behavior were not decided.

## 2026-10-30 — Normal-exit behavior clarified

- On normal app exit, stop the container and remove the runtime instance.
- Preserve app data in standard host locations and migrate it across app updates.
- Preserving the full writable container layer was not selected as a requirement. Exact locations, failed-migration recovery, and user cleanup controls remain open.

## 2026-10-30 — Naming exploration

- **Tandem** — suggests an integrated, approachable desktop whose parts work together.
- **Lattice** — suggests modular components arranged into a coherent system.
- **Stride** — emphasizes a fast, smooth everyday workflow.
- **Tessera** — evokes distinct pieces forming a unified whole; more distinctive, but less immediately self-explanatory.
- These are candidates only. No name has been selected, and availability has not been checked.

## 2026-10-30 — Modern naming candidates

- **Atria** — a central space for apps and windows.
- **Vela** — concise and smooth, with a contemporary feel.
- **Modo** — suggests adaptable modes and workflows.
- **Nexa** — suggests connected components and applications.
- **Rove** — suggests fluid movement through everyday work.
- **Kivo** — short, invented, and brand-forward.
- These are additional proposals only; availability has not been checked.

## 2026-10-30 — Working codename selected

- The user selected **LUCIA** as the project's working codename.
- The public product name and any acronym expansion remain undecided; availability has not been checked.