---
name: testing
description: How my-term is tested and what runs when. Read before claiming anything works and before every commit.
---

# Testing

Nothing is done until it ran. Report real results.

| Layer | What |
| --- | --- |
| Unit, property | `cargo test -p <crate>`; more cases with `PROPTEST_CASES=10000` |
| Conformance | esctest2, vttest, differential (`vt-conformance` skill) |
| Fuzz | parser, wire messages, settings, image decoders |
| Survival | killing windows and hosts (`session-host` skill) |
| Image | rendered cells compared with approved pictures |
| Interface | Qt Quick Test: roles, names, keyboard, focus |
| Real programs | bash, zsh, fish, PowerShell, vim, tmux, less, htop, ssh, command-line agents (Claude Code, Codex) |

## What runs when
- While writing: the tests of what is being changed, once.
- Before a commit: `cargo fmt --all --check`, clippy with `-D warnings`, and the tests of the changed
  crates and those that depend on them. A change to `Cargo.toml` or `Cargo.lock` affects all.
- After agents worked: the main session runs those tests again on the combined tree; an agent's green run
  covers only its own part.
- End of a milestone: everything, 10,000 property cases, long fuzzing, each system and desktop.
- CI: everything, on every push, on three systems.

## Running the app
Synthetic keys and clicks go only to a private display, a nested compositor or a VM, never to the owner's
session: their focus is theirs. Tests use their own runtime directory, so they never touch the owner's
real sessions. Screenshots go to a scratch folder and show only our window.

Never weaken or ignore a test to get it green.
