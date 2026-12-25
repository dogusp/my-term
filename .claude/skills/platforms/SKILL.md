---
name: platforms
description: The rules for supporting Linux, Windows and macOS in my-term - where system code lives, what differs, what counts as supported. Read before touching crates/platform or anything system-specific.
---

# Three systems

## Rules
- One interface per need in `crates/platform`, one file per system. Tests of the interface run on all three.
- "Supported" means it ran there. Status is kept per system in ROADMAP; an untested one says "not verified".
- Look behaviour up in the system's documentation or source. What only a run can show, the main session runs;
  until then it is marked unknown.

## What differs
- **Linux**: Wayland first, X11 too; KDE, GNOME and a plain compositor. A process may be ended at logout
  (`KillUserProcesses`), and one started from a desktop shares the launcher's cgroup.
- **Windows**: ConPTY sits between program and terminal and rewrites output. No signals; console control
  events and job objects instead. Paths, quoting and environment have their own rules. WSL shells are
  Linux programs behind a Windows one. High contrast themes and snap layouts are expected.
- **macOS**: Command, not Control, for our shortcuts, so Control reaches the program untouched. The Option
  key types characters or acts as Meta: a setting. Apps started from Finder get a minimal environment, so
  the shell starts as a login shell.
- **Everywhere**: input methods, dead keys and AltGr must work. On a Turkish keyboard `@ # $ { [ ] } \ |`
  come from AltGr; a shortcut never takes them.
