---
name: testing
description: How my-term is tested and what runs when. Read before claiming anything works and before every commit.
---

# Testing

Nothing works until it ran; until then it is "not built". Report real results.

| Layer | What |
| --- | --- |
| Unit, property | `cargo test`; more cases with `PROPTEST_CASES=10000` |
| Conformance | esctest2, vttest, differential (`vt-conformance` skill) |
| Fuzz | parser, wire messages, settings, image decoders |
| Survival | killing windows and hosts (`session-host` skill) |
| Image | rendered cells compared with approved pictures |
| Interface | Qt Quick Test: roles, names, keyboard, focus |
| Real programs | bash, zsh, fish, PowerShell, vim, tmux, less, htop, ssh, command-line agents (Claude Code, Codex) |

## What runs when
"Write first, build once" in `CLAUDE.md` is the rule. Only the main session compiles or runs anything.
- While writing: nothing but `cargo fmt`. Tests are written complete, together with the code.
- The build, on the owner's word, one cargo run at a time:
  1. `Cargo.lock` up to date: `--locked` stops on a missing or old one, so the main session updates it first
     and reads what changed.
  2. `cargo check --workspace --all-targets --keep-going --locked`, mended in bulk, until there are no errors.
  3. `cargo clippy --workspace --all-targets --keep-going --locked`, until there are no warnings.
  4. `MY_TERM_TEST_DISPLAY=visible cargo test --workspace --no-fail-fast --locked`, once. After a mend: what
     failed and what it touched.
  5. The program itself, on the real screen (below).
- Keep each round's output in a log in the scratch folder: progress is reported from it. Delete it at the end.
- Before a commit: that build is green, and so is `cargo fmt --all --check`.
- End of a milestone: also 10,000 property cases, long fuzzing, each system and desktop.
- CI: everything, on every push, on three systems.

## Running the app
"On the computer's own screen" in `CLAUDE.md` is the rule. Only the main session runs it.
- **The switch.** Everything that opens a window reads `MY_TERM_TEST_DISPLAY`. `visible`: the test display is a
  window on the owner's desktop (on Linux a nested `kwin_wayland --wayland-display "$WAYLAND_DISPLAY"`).
  `hidden`: no screen, set only by CI. Any other value, or none, is an error that says so: a test never
  goes hidden by itself. Here every command sets `MY_TERM_TEST_DISPLAY=visible`.
- **Input.** Keys and clicks go to the test's own window or nested display, addressed there, never to
  whatever has the focus on the desktop. Where that cannot be guaranteed: ask first.
- **Data.** Each run gets its own home, settings, runtime and session folders with made-up content, so it
  never reaches the owner's real sessions. Screenshots go to a scratch folder and show only our window.
- **Many windows.** Say beforehand about how many and how long. Too much at once: fewer in parallel, not fewer
  tests.
- **Looking.** Mouse and keyboard, light and dark, every changed screen. Report what was seen, and on which
  system, desktop, and Wayland or X11. Then close it all, nested displays too.
- **A virtual machine** (Windows) runs with its window open on the desktop.

Never weaken or ignore a test to get it green.
