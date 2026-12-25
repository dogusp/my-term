---
name: vt-conformance
description: How my-term's terminal core is kept correct - sources, esctest2, vttest, differential tests, widths, known traps. Read before changing crates/vt.
---

# Terminal conformance

## Sources, in order
xterm's `ctlseqs`, then DEC STD 070 and the VT manuals, then ECMA-48. Newer protocols (kitty keyboard and
graphics, OSC 8, OSC 133, modes 2026 and 2027) follow their own documents. Read them; do not recall them.

## Proof
Written with the change, run by the main session in the build.
- **esctest2** with xterm's expectations, each test in its own process. Numbers to beat, of 596 (my-cm,
  2026-12-22): wezterm-term 339, alacritty_terminal 278. esctest2 reads the screen back through DECRQCRA;
  the harness answers that from the grid, the product never does.
- **vttest**, screens saved as text and rendition and compared.
- **Split invariance**: any stream cut at any place gives the same state (property test).
- **Differential** against `alacritty_terminal`, with every known difference listed and explained.
- **Fuzzing** with the grid's invariants checked after every chunk.

## Traps other cores fell into (measured in my-cm)
- One-column grids: a panic, or allocation without end when wide characters reflow.
- A UTF-8 character cut between two reads can swallow the ESC after it.
- Scrolling inside a region while the user reads the scrollback moves the view outside the grid.
- A block selection starting right of the last column reads outside the grid.
- REP, DECALN and insert mode turn a few bytes into millions of cell writes.
- Synchronised output needs a deadline that a new update does not renew.
- CUU and CUD stop at the scroll margins; mode 1049 saves and restores the cursor.

## Rules
Announce only what works: a mode or attribute we do not implement is not reported as supported.
