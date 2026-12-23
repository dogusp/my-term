---
name: cxx-qt-bridge
description: How my-term connects Rust to Qt Quick with cxx-qt - objects, models, threads, the terminal item, the build. Read before touching app/.
---

# The cxx-qt bridge

`cxx-qt` changes between minor versions: pin one, and check patterns against that version's book
(https://kdab.github.io/cxx-qt/book/).

- One bridge module per exposed object in `app/src/bridge/`, with a plain-Rust **view module** beside it
  that decides what is shown. View modules are tested without Qt; the object only copies.
- Lists are models changed by insert, remove and move, never by a reset for a small change.
- Terminal cells never cross as properties: the item takes whole updates on Qt's render thread.
- The Qt thread owns every object. Other threads reach one through `qt_thread().queue(...)`. An invokable
  sends a command and returns; it never waits.
- Private Qt API, if there is no other way, lives in one C++ file, with the reason and the Qt version.
- Switch off Qt's desktop settings awareness on Linux: otherwise KDE's platform theme and its libraries
  load into the program (found in my-cm).
