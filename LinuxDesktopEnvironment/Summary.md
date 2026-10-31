# Summary — Linux Desktop Environment

*Single source of truth for this exploratory session. User decisions are recorded below; remaining questions are open.*

## Scope

Design and build an integrated Linux desktop environment for general desktop users, initially targeting modern desktops and laptops and Ubuntu LTS. Prioritize simplicity, performance, and consistency. The intended scope includes the shell, compositor/window management, panel/launcher/notifications, settings, and core apps, with most components built in-house. Applications launch as `containerd`-managed instances, with native-feeling integration, permission-mediated host access, and strong isolation by default. These are product directions; detailed architecture and implementation remain open.

Potential areas of investigation include the desktop shell and workflow, window management and display protocol, settings and system integration, application compatibility, accessibility, security, performance, hardware support, and maintenance. These are prompts for exploration, not a prescribed architecture.

## Background and confidence

- 🟢 **Broad orientation:** A complete desktop experience involves more than window placement; the visible shell and its integration with applications and system services affect the overall user experience.
- 🟡 **To verify for a chosen target:** Display protocols, compositor capabilities, toolkit support, portal behavior, packaging, and distribution integration vary by software and version. No specific compatibility claim has been confirmed for this session.

## Open questions

- Should LUCIA remain a working codename, or become the public product name? Is an acronym expansion desired?
- How should app data migrations be defined and recovered if an update migration fails?
- What controls should users have to back up, export, reset, or remove app data?

## Codename

**LUCIA** is the current working codename. It is not yet the final public name, and no acronym expansion or name-availability check has been confirmed.

## What's next?

Keep using LUCIA as the working codename while refining the open architecture and data-lifecycle questions. Decide separately whether to adopt it publicly and whether to define an acronym expansion.

## Resolved

- ✅ **RESOLVED — Session goal:** design and build a new Linux desktop environment.
> *Resume:* The session is a design exercise, not a comparison or customization of existing environments. User needs and technical architecture remain undecided.
- ✅ **RESOLVED — Primary audience and workflows:** general desktop users, with everyday browsing, communication, and personal computing as the initial workflow focus.
> *Resume:* Use mainstream personal computing as the baseline. This does not rule out accessibility needs or future specialized workflows; detailed personas and priorities remain open.
- ✅ **RESOLVED — Hardware baseline:** modern desktop and laptop systems, with GPU and graphics support important to the design.
> *Resume:* This establishes a general hardware class, not a minimum specification. GPU vendors, performance targets, memory floor, display requirements, and peripheral support remain unspecified.
- ✅ **RESOLVED — Distribution family:** Debian/Ubuntu family.
> *Resume:* Use the Debian/Ubuntu ecosystem as the initial target. The specific distribution(s), release(s), and packaging approach are not selected yet.
- ✅ **RESOLVED — First supported distribution:** Ubuntu LTS.
> *Resume:* Begin with Ubuntu LTS as the initial supported distribution. Select the specific LTS release when implementation timing and compatibility requirements are clearer; Debian stable is not part of the initial target unless revisited.
- ✅ **RESOLVED — Leading product priorities:** simplicity, performance, and consistency.
> *Resume:* Use these three qualities to guide tradeoffs and evaluate the experience. Other qualities, including accessibility, privacy, stability, and configurability, remain relevant but were not selected as the top priorities.
- ✅ **RESOLVED — Product scope:** an integrated desktop environment covering shell/workspaces, compositor/window management, panel/launcher/notifications, settings, and core desktop apps; build most components in-house.
> *Resume:* The intended product is broad rather than a shell-only customization. "Most in-house" leaves room to reuse established Linux components when that is the better engineering choice; specific boundaries are not yet selected.
- ✅ **RESOLVED — Evaluation evidence:** compatibility testing, performance benchmarks, security review, and maintenance/ecosystem health.
> *Resume:* Use these evidence sources to evaluate design and implementation options. User research and accessibility testing were not selected as primary methods in this answer, but remain relevant considerations rather than exclusions.
- ✅ **RESOLVED — Application process model:** `containerd` manages application processes; launching an app creates a container instance.
> *Resume:* Treat app-per-container launch behavior as a product requirement. The shell/compositor placement, container image and packaging format, instance reuse and shutdown behavior, and desktop-service integration remain open.
- ✅ **RESOLVED — Containerized app integration:** apps should feel native, with permission-mediated host access and strong isolation by default; GPU acceleration and inter-app workflows are important.
> *Resume:* The target balances desktop usability with least-privilege access. The exact permission UX, host APIs, GPU device access, and security boundaries still need design and testing.
- ✅ **RESOLVED — Crash behavior:** automatically restart app containers after crashes.
> *Resume:* Crash recovery is desired. Restart limits, backoff, user notification, and handling repeated crashes remain to be designed.
- ✅ **RESOLVED — Normal app exit:** stop the container and remove the stopped instance, while preserving app data in standard host locations for later launches.
> *Resume:* Runtime instances are disposable. Persistent app data should use standard host locations and migrate across app updates. Preserving the full writable container layer was not selected as a requirement; exact locations, migration behavior, and cleanup remain open.
- ✅ **RESOLVED — Working codename:** LUCIA.
> *Resume:* Use LUCIA to refer to the project during exploration. This does not decide the final public product name or an acronym expansion.