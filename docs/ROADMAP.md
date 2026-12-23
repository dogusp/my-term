# my-term roadmap

Work is tracked here and nowhere else.

## Now

- [x] Four founding decisions (2026-12-23, the owner)
- [x] Repository prepared: rules, agents, skills, plan (2026-12-23)
- [x] First round of drawings (2026-12-23)
- [x] The owner chose B with C's pane, and the features of the first release (2026-12-23)
- [x] Second round drawn: the approved features, first start, narrow window, icons (2026-12-23)
- [ ] **The owner approves the second round and picks an icon**
- [ ] The missing screens drawn and approved (DESIGN "Not drawn yet")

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
- **M4 Commands and sessions.** Shell integrations, the ledger, palette, keeping and
  reopening sessions, notices, output actions, scroll bar marks, picking by letter, workspaces.
  *To settle first:* how folding works on rows still on the live screen, without changing the grid.
- **M5 Graphics and the rest.** Kitty graphics, ligatures, drop-down terminal, hiding secrets,
  history search.
- **M6 Finish.** Accessibility, performance, packages, guide, the owner's test, then one release.
- **After the release.** Sessions that persist on a remote host over SSH; needs a program on the server.

## Open decisions

| Decision | Options | Recommended |
| --- | --- | --- |
| Sixel images besides kitty graphics | yes · no | yes in M5: older programs still use it, and it needs strict limits |
| Packages | per system, settled before M6 | direct downloads from GitHub first; Flatpak needs a look, as a sandbox and host shells conflict |

## Things only the owner can do

| What | Needed for |
| --- | --- |
| Approve the second round of drawings | M1's window |
| Try the macOS package on the owner's Mac, unsigned, through "Open Anyway" (2026-12-23) | macOS stays "not verified" until then |

Windows is tried in a clone of the owner's KVM virtual machine, never in the original (2026-12-23).
