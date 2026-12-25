# my-term

The owner's own terminal emulator for **Linux, Windows and macOS**: a Rust core of our own, a Qt Quick
interface, sessions that outlive the window. The goal is the best terminal there is, however long it
takes. It stands on its own: no code is shared with the owner's other projects.

Read `docs/ARCHITECTURE.md`, `docs/ROADMAP.md` and `docs/DESIGN.md` before any work: they are the plan.

## Hard rules

- **Never lose a session.** A crash, close or update of the window never ends a shell or a running
  command. Every change to the session host is judged by this first (`session-host` skill).
- **Output is untrusted.** Anything printed may be written by an attacker: a file shown with `cat`, a
  remote host, a build log. It never runs, opens, copies or reports anything back on its own
  (`untrusted-output` skill).
- **Correct before clever.** The terminal does what the specification and xterm do; a difference is a
  bug or a decision written in ARCHITECTURE. Our interface never changes the grid a program sees.
- **Speed is measured, never claimed.** A statement about latency, throughput or memory carries the
  machine, the method and the number (`rendering` skill).
- **Three systems from the start** (the owner, 2026-12-23). What belongs to one system stands behind an
  interface with one file per system, never as `cfg` branches through logic. A system counts as
  supported only after my-term ran on it; a green build is not a run (`platforms` skill).
- **No desktop dependency.** No KDE Frameworks, Kirigami, libadwaita or desktop styles. Our own
  controls draw everything; fonts are bundled. On Linux only freedesktop standards and portals;
  Wayland first, X11 too.
- **The boundary.** All logic and state live in Rust (`crates/`); QML only draws and reports input.
- **Everything in the repository is English**: code, comments, docs, tests, messages, commits, mock-ups
  and the interface, which has no translations. (Conversation with the owner is Turkish.)
- **Free and open source, forever**: GPL-3.0-or-later. No paid tier, ads, telemetry or server of ours.
- **The repository is public.** No real host names, IPs, user names, shell history, recordings of real
  sessions or credentials, not in tests or screenshots either. Read the diff before every commit.
- **No shortcuts.** No stub left behind, no workaround in place of the cause, no test skipped or
  weakened. Every change in behaviour comes with its tests.
- **Verification is real.** Something works only after it ran; say where (system, desktop, Wayland or
  X11). What was not verified is written as "not verified".

## How to work

- **Do not ask; decide and continue** (the owner, 2026-12-23). Every decision, technical or visual, is
  taken by industry standards, and it is always the most correct and most solid path, never the shortest
  or the one with the least work. For this repository this replaces the global "decisions first" rule:
  - look at the real options first (specification, documentation, upstream source, a measurement), then
    choose; "faster to build" is never a reason, and a costlier right way is still the right way;
  - write the decision down with its date, the options left out and the reason: ARCHITECTURE for
    technical ones, DESIGN for the interface, the headline below;
  - tell the owner in the report; they review afterwards, and a correction from them is final;
  - what the owner already decided is not changed. New evidence against it is reported, with numbers.
- **What still needs the owner's word**, because it cannot be taken back or needs their hands: a release;
  the start of a build ("Write first, build once"); `git commit` and `git push` (next rule); deleting or
  changing anything of theirs outside this repository; money, accounts and signing identities; trying the
  package on their Mac.
- **Screens are drawn first**, dark and light, on the design canvas, in the approved look; then they are
  built. A new screen in that look does not wait for approval. A change of the look itself does.
- **Commit and push only with the owner's permission, asked each time.** No attribution trailers.
- **Never release on your own.** No tag, GitHub release or package until the owner tested the build and
  says to release.
- **`main` only**: no feature branches, worktrees or agent isolation (`.claude/settings.json` and a hook
  deny them). Agents share one tree and never stage. The main session stages by path and reads
  `git diff --cached`. Nobody runs `git add -A`, `stash`, `reset --hard`, `checkout -- .` or `clean`.
- **Write first, build once** (the owner, 2026-12-25, permanent).
  1. **Agents only write.** Each writes its whole part: code, docs and complete tests. No agent compiles or
     runs anything: no `cargo build`, `check`, `clippy`, `test` or `run`. `cargo fmt` is fine. As no compiler
     tells them, they read the types and signatures they use at their source, and their own diff from start
     to end.
  2. **Agents review every part by reading**, also without building. The writer mends what the review finds.
  3. **Everybody works in the repository itself**: no copies of the code, no patches to join, no second target
     folder. Each agent has its own area; two parts that need the same file come one after the other. Agents
     never stage, commit, stash, reset or check out. The main session looks through everything.
  4. **At most 5 agents at the same time**, of any type, reviewers, background agents and workflows included.
     The rest waits in a queue. Agents start no agents of their own.
  5. **The build starts only when the owner says so.** When all the code is written and reviewed, the main
     session says it is ready and waits for their word.
  6. **The main session builds, once for everything**, in this order:
     - `cargo check --workspace --all-targets --keep-going --locked`, so that all errors that can be found
       come in one round. Mend them in bulk and repeat until there are none. Crates that depend on a broken
       one are only checked in the next round, so new errors there are normal.
     - `cargo clippy` over the workspace with the same flags; mend the warnings in bulk.
     - All tests once, with `--no-fail-fast`. After a mend, only what failed and what the mend touched.
     - Run the program itself.
  7. **The main session mends everything that falls in the build** itself, never an agent.
  8. **Never two cargo runs in the same target folder at once**: the second only waits for the first.
  9. **Nothing is left out for speed**: no test skipped, weakened or made smaller, no warning silenced without
     a reason. A cause is mended, not its symptom.
  10. **Say plainly "not built"** until the build was green. Never write "works" before it ran. When the owner
      asks how far it is, look at the log first, and give the round, the number of errors and what is left.
  11. **Clean up afterwards**: scratch files and build output that is no longer needed are deleted. Look at
      anything you did not create before deleting it, and ask the owner if it holds something unexpected.
- **Code is committed only after that build was green.** At the end of a milestone the long runs come too
  (`testing` skill). CI runs the whole suite on every push; a red CI comes first.
- **Agents** in `.claude/agents/`: `vt-core`, `session-host`, `renderer`, `platform-integration`,
  `rust-core`, `qml-ui` (after `ux-designer`), `test-engineer`, `code-reviewer`, `security-reviewer`,
  `release-engineer`. Independent parts are written in parallel, within the limit above.
  An agent's report is not proof: look at drawings and screens yourself.
- **Skills** in `.claude/skills/`: `vt-conformance`, `untrusted-output`, `session-host`, `rendering`,
  `platforms`, `testing`, `cxx-qt-bridge`, `qml-controls`, `release`. Read the one for your area first.
- **On the computer's own screen** (the owner, 2026-12-25, permanent).
  1. **Every test that opens the application, and every run to look at it, happens on this computer's real
     screen**, where the owner can watch. No hidden display: no Xvfb, no virtual compositor, no headless
     browser, no offscreen platform.
  2. **Tests that start a display of their own stay isolated but visible**: it runs as a window on the owner's
     desktop, for example a nested `kwin_wayland` with `--wayland-display` instead of `--virtual`, or a
     browser in headed mode. The switch is `MY_TERM_TEST_DISPLAY`: always `visible` here, `hidden` only in
     CI, which has no screen.
  3. **Simulated keys and clicks go only into the test's own window or display**, never into the owner's other
     windows. If that cannot be guaranteed for a test, tell the owner and ask before running it.
  4. **Made-up data and folders of their own** for tests and trial runs, never the owner's real accounts,
     files, passwords or settings.
  5. **Before a run that opens many windows**, tell the owner about how many there will be and how long it
     takes. If they disturb each other or the owner, run fewer at the same time; never skip a test for it.
  6. **Looking at it is part of the work**: open the changed screens, use them with mouse and keyboard, light
     and dark, and tell the owner what was seen and where it ran. Close what was opened when done.
  7. Tests without a window (unit tests, parsers, database) stay as they are.
- **`.claude/settings.json` and `.claude/hooks/` run code** on the machine of whoever opens this
  repository: review changes like executable code. Their tests:
  `python3 -I -m unittest discover -s .claude/hooks -p 'test_*.py'`.
- **Tracking** is `docs/ROADMAP.md` and Claude's local project memory. No InfraWise Desk items, ever (the
  owner, 2026-12-23).

## Design decisions

- **Name: `my-term`** (2026-12-23), a technical name like its siblings.
- **Rust + Qt Quick through `cxx-qt`** (2026-12-23, the owner), over a toolkit of our own and Ada/SPARK.
  The terminal area is drawn by our own GPU renderer inside Qt's scene graph. Key-to-screen latency is
  measured in M0; if Qt costs too much there, the decision is reopened with the numbers.
- **Our own terminal core** (2026-12-23, the owner), over `alacritty_terminal` and `libghostty-vt`.
- **Persistent sessions from the start** (2026-12-23, the owner): shells live in a process apart from the
  window.
- **Linux, Windows and macOS from the start** (2026-12-23, the owner). Windows is tried in a clone of the
  owner's virtual machine, never the original; the owner tries the unsigned macOS package.
- **App icon: 2 "Prompt"** (2026-12-23, the owner): it stays readable at 20 px.
- **Sixel pictures beside kitty graphics** (2026-12-23), in M5: older programs still use them. Strict limits.
- **Packages: direct downloads from GitHub first** (2026-12-23); the formats are settled before M6.
- **The look: B "Ledger", with C's sessions pane opened on demand** (2026-12-23, the owner), DESIGN.
- **Features of the first release** (2026-12-23, the owner): notices when a command ends or waits, actions on
  a command's output (copy, fold, compare), failures marked in the scroll bar, workspaces, picking by
  letter, a drop-down terminal, hiding what looks like a secret, searching history (off by default).
  **After it:** sessions that persist on a remote host over SSH.
- **Agent programs run well inside** (2026-12-23, the owner): command-line agents such as Claude Code and
  Codex are programs we test with, like vim and tmux. They get no special access and no feature of their own.
- **Not wanted** (2026-12-23, the owner): a special look or guard for production hosts, AI features, a
  control interface or MCP server for agents, accounts and cloud sync, a plugin store. Do not propose them
  again.

## Open decisions

In `docs/ROADMAP.md`, "To decide": each is taken by the rule above when its milestone needs it.
