# 2026-10-30 — Linux Desktop Environment

## Session overview

An exploration of designing and building an integrated Linux desktop environment, currently using the codename **LUCIA**. The initial audience is general desktop users on modern desktops and laptops, with Ubuntu LTS as the first supported target. The scope includes the shell, compositor/window management, panel/launcher/notifications, settings, and core desktop apps, with most components built in-house. Applications should run as container instances managed by `containerd`; instances are removed on normal exit while app data persists separately. Apps should have native-feeling integration, permission-mediated host access, and strong isolation by default. Simplicity, performance, and consistency are the leading priorities; detailed architecture and public naming remain open.

No architecture or implementation details have been selected. See [Summary.md](./Summary.md) for current framing and open questions, and [Thoughts.md](./Thoughts.md) for the chronological exploration notes.

## Files

| File | Purpose |
| --- | --- |
| `ReadMe.md` | Session overview, date, and links |
| `Summary.md` | Distilled framing and open questions |
| `Thoughts.md` | Raw, chronological exploration notes |

## Related sessions

None yet. Past sessions are inspiration, not ground truth.