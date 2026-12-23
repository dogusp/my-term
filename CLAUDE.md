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

- **Decisions first.** Open decisions go to the owner with options, pros and cons and a recommendation
  for the best result. The answer is recorded below with its date, its reasoning in the docs.
- **Screens are drawn first**, dark and light, on the design canvas; no interface code is written for a
  screen until the owner approved its drawing.
- **Commit and push only with the owner's permission, asked each time.** No attribution trailers.
- **Never release on your own.** No tag, GitHub release or package until the owner tested the build and
  says to release.
- **`main` only**: no feature branches, worktrees or agent isolation (`.claude/settings.json` and a hook
  deny them). Agents share one tree: each stages only its own files by path, reads
  `git diff --cached`, and never runs `git add -A`, `stash`, `reset --hard`, `checkout -- .` or `clean`.
- **Test what changed, once.** While writing: the tests of the changed crates or QML files. Before a
  commit: fmt, clippy and the tests of the changed crates and their dependents. At the end of a
  milestone: everything, with the long runs. CI runs the whole suite on every push; a red CI comes first.
- **Agents** in `.claude/agents/`: `vt-core`, `session-host`, `renderer`, `platform-integration`,
  `rust-core`, `qml-ui` (after `ux-designer`), `test-engineer`, `code-reviewer`, `security-reviewer`,
  `release-engineer`. Independent parts run in parallel; reviewers' findings are fixed before a commit.
  An agent's report is not proof: look at drawings and screens yourself.
- **Skills** in `.claude/skills/`: `vt-conformance`, `untrusted-output`, `session-host`, `rendering`,
  `platforms`, `testing`, `cxx-qt-bridge`, `qml-controls`, `release`. Read the one for your area first.
- **Synthetic input never goes to the owner's desktop**, only to a private display or a VM.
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
- **The look: B "Ledger", with C's sessions pane opened on demand** (2026-12-23, the owner), DESIGN.
- **Features of the first release** (2026-12-23, the owner): notices when a command ends or waits, actions on
  a command's output (copy, fold, compare), failures marked in the scroll bar, workspaces, picking by
  letter, a drop-down terminal, hiding what looks like a secret, searching history (off by default).
  **After it:** sessions that persist on a remote host over SSH.
- **Not wanted** (2026-12-23, the owner): a special look or guard for production hosts, AI features,
  accounts and cloud sync, a plugin store. Do not propose them again.

## Open decisions

Listed with options and recommendations in `docs/ROADMAP.md`, "Open decisions".
