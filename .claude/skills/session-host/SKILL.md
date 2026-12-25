---
name: session-host
description: The invariants of my-term's session host - what survives what, attaching, versions, process lifetime on each system - and how to prove them. Read before changing crates/host or crates/wire.
---

# Session host

## Invariants
1. The window can be killed at any moment without a session noticing.
2. A window of version N attaches to a host of version N-1. Updating never ends a session.
3. Attaching shows exactly the state the host has: grid, scrollback, modes, cursor, title.
4. A shell never blocks because no window is attached; the scrollback keeps its limit.
5. Ending a session ends its whole process tree and says so when something stays alive.
6. Only the same user can connect, checked by the system, not by a secret in a file.
7. No orphans: a host whose shell ended and whose result was seen goes away.
8. The user can always see what is running without a window, and end it.

## Limits to say plainly
Reboot ends everything; logging out may. Never promise more in the interface or the README.

## Proof
Written as tests with the change, run by the main session in the build.

Kill the window with SIGKILL (`TerminateProcess` on Windows) at every step of attach, resize and update;
fill the pipe and stop reading; attach twice at once; connect as another user; keep a recorded host of
the previous version in the tests. All on each of the three systems.
