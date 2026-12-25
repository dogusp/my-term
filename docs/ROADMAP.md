# my-term roadmap

Work is tracked here and nowhere else.

## Now

- [x] Four founding decisions (2026-12-23, the owner)
- [x] Repository prepared: rules, agents, skills, plan (2026-12-23)
- [x] First round of drawings (2026-12-23)
- [x] The owner chose B with C's pane, and the features of the first release (2026-12-23)
- [x] Second round drawn: the approved features, first start, narrow window, icons (2026-12-23)
- [x] The owner approved the second round and icon 2 (2026-12-23)
- [x] Third round drawn: every settings page, menus, failures, high contrast, light (2026-12-23)
- [ ] M0, when the owner says to start

## Milestones

- **M0 Measurements.** Key-to-screen latency of Qt Quick with our own item, next to the terminals people
  use, on one machine with one method; targets are set from those numbers. ConPTY's effect on output;
  hosts outliving the window on all three systems; one host or many; font stack; character widths.
  *Done when* every "M0" in ARCHITECTURE is a decision with its evidence.
- **M1 Skeleton.** Workspace, CI on three systems, window, host, versioned protocol. *Done when* a shell
  opens on each system and survives killing the window.
- **M2 Core.** Parser, grid, scrollback, modes, replies; esctest2, vttest, fuzzing, differential tests.
  *Done when* it passes more of esctest2 than any core measured, and every remaining failure is explained.
- **M3 Everyday terminal.** Renderer, input methods, selection, clipboard, paste check, tabs, splits,
  find, themes, settings. *Done when* the owner uses it for daily work.
  *Also done when* command-line agents (Claude Code, Codex) run without flicker, take Shift+Enter and
  multi-line paste, and long output stays quick to scroll.
- **M4 Commands and sessions.** Shell integrations, the ledger, palette, keeping and
  reopening sessions, notices, output actions, scroll bar marks, picking by letter, workspaces.
  An agent keeps working with the window closed, and a notice comes when it ends or waits for an answer.
  *To settle first:* how folding works on rows still on the live screen, without changing the grid.
- **M5 Graphics and the rest.** Kitty graphics, ligatures, drop-down terminal, hiding secrets,
  history search.
- **M6 Finish.** Accessibility, performance, packages, guide, the owner's test, then one release.
- **After the release.** Sessions that persist on a remote host over SSH; needs a program on the server.

## To decide

Taken without asking, by the rule in `CLAUDE.md`, when the milestone needs it.

| Decision | Options | Leaning |
| --- | --- | --- |
| Packages | per system, settled before M6 | direct downloads from GitHub first; Flatpak needs a look, as a sandbox and host shells conflict |

## Things only the owner can do

| What | Needed for |
| --- | --- |
| Say when the work starts | M0 |
| Say when each build starts, once the code is written and reviewed | every milestone |
| Try the macOS package on the owner's Mac, unsigned, through "Open Anyway" (2026-12-23) | macOS stays "not verified" until then |

Windows is tried in a clone of the owner's KVM virtual machine, never in the original (2026-12-23).
