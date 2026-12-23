# my-term architecture

Status: draft of 2026-12-23. The four decisions in `CLAUDE.md` are the owner's. Everything marked
**M0** is a proposal that M0 measures or settles before code depends on it.

## 1. Processes

```
my-term (window)                 my-term-host (sessions)
Qt Quick, renderer, input  <-->  pty or ConPTY, terminal core, scrollback
no pty, no parser                no Qt, no window, no network
```

- The host owns the shell, parses its output and holds the grid and scrollback. The window receives
  changes to the grid and sends input. Closing or crashing the window leaves the host running.
- **M0:** one host per session, or one for all. One per session keeps a crash of the core to one
  session, at a cost in memory and start time that has to be measured. Recommended: one per session.
- **What persistence does not cover, said plainly in the interface:** a reboot ends every process, and
  so may logging out (`KillUserProcesses` of systemd-logind, Windows sign-out, macOS log-out). Layout,
  directories and scrollback can come back after that; running programs cannot.
- **M0:** the host must outlive the window's job, cgroup or console on each system.

### Between the two

- Unix domain socket in a directory only the user can enter, with the peer's user id checked; on
  Windows a named pipe whose access list holds only the user.
- The protocol is versioned from its first message. An updated window must attach to a host of the
  previous version, because updating never ends a session. Both ends treat the other as untrusted
  input: bounded sizes, fuzzed decoders.
- Reaching the socket means typing into the user's shells. Another program of the same user can already
  do as much in other ways; other users cannot, and tests prove it.

## 2. Terminal core (`crates/vt`)

- A parser (DEC ANSI state machine, UTF-8), a grid with scrollback, modes, replies, selection and
  search. No I/O, no clock, no system calls: bytes and events in, changes and replies out. That makes it
  deterministic, testable and fuzzable.
- **Why our own.** Measured in the owner's my-cm on 2026-12-22 (esctest2, 596 counted tests):
  `wezterm-term` 339, `alacritty_terminal` 278, `rio-vt` 273. None is complete. The same work found
  faults to design out: an endless OSC string growing to 1 GiB, 10 million combining marks on one cell
  taking 44 s, one-column grids panicking.
- **Designed in from the start:** left and right margins, soft reset, synchronised output, kitty keyboard
  and graphics, OSC 8 links, OSC 133 command marks, reflow, compressed scrollback, limits on every
  input that can grow, and a bound on the work one read may cause.
- **Width of characters (M0).** Programs place the cursor by their system's `wcwidth`; terminals that
  join emoji sequences disagree with it. Proposal: the `wcwidth` rule by default, grapheme clusters
  when a program asks through mode 2027.
- `alacritty_terminal` is used in tests only, as a second opinion for differential tests.

### Commands

Marks come from the shell through OSC 133: prompt, input, output, end with exit status. Integrations for
bash, zsh, fish and PowerShell are ours, small and readable, and can be switched off. A shell without
them works as a plain terminal. A program can print false marks, so they only ever affect what is
displayed: they never decide what runs.

## 3. Drawing (`crates/render`, `app/`)

- Our own renderer inside Qt Quick through its render hardware interface: Vulkan or OpenGL, Direct3D on
  Windows, Metal on macOS. Glyph atlas, instanced cells, only changed rows uploaded. Nothing is drawn
  while nothing changes.
- **M0:** shaping and rasterising (HarfBuzz with each system's rasteriser, or one Rust stack
  everywhere), and the class of Qt API used.
- Results and lines between commands are drawn over the grid. They never take a column or a row, so a
  program is never resized by our interface; where text reaches them, the text wins.

## 4. Per system (`crates/platform`)

| Part | Linux | Windows | macOS |
| --- | --- | --- | --- |
| Terminal device | pty | ConPTY | pty |
| Window transport | Unix socket | named pipe | Unix socket |
| Light or dark, notifications | portals | Windows APIs | AppKit |
| Window frame | our own title bar | our own, with snap layouts | the system's buttons in our bar |
| Shells | `$SHELL` | PowerShell, cmd, WSL, Git Bash | `$SHELL` |

ConPTY passes output through its own console before we see it. What it changes or drops, and whether we
ship a newer one with my-term, is an **M0** question.

## 5. Threats

| Threat | Answer |
| --- | --- |
| Printed text reads or sets the clipboard | reads never; writes refused by default |
| Replies used to type commands | replies never contain text the program chose |
| Links that hide their target | target shown; only `http`, `https`, `mailto`, opened by a click |
| Pasted line breaks, hidden or direction characters | shown for review before anything is sent |
| Endless strings, marks, images | hard limits; bounded work per read |
| Another user of the machine | private socket directory and peer check |
| Secrets left on disk | scrollback is written to disk only if the user switches it on (M0: how) |

## 6. Code layout (planned)

```
crates/vt         terminal core, no I/O        crates/host      session host program
crates/wire       messages between the two     crates/platform  one file per system
crates/render     glyphs, atlas, draw lists    crates/settings  my-term.toml
app/              window: cxx-qt, QML          research/        M0 measurements, standalone
```
