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
  4. `cargo test --workspace --no-fail-fast --locked`, once. After a mend: what failed and what it touched.
  5. The program itself.
- Keep each round's output in a log in the scratch folder: progress is reported from it. Delete it at the end.
- Before a commit: that build is green, and so is `cargo fmt --all --check`.
- End of a milestone: also 10,000 property cases, long fuzzing, each system and desktop.
- CI: everything, on every push, on three systems.

## Running the app
Synthetic keys and clicks go only to a private display, a nested compositor or a VM, never to the owner's
session: their focus is theirs. Tests use their own runtime directory, so they never touch the owner's
real sessions. Screenshots go to a scratch folder and show only our window.

Never weaken or ignore a test to get it green.
