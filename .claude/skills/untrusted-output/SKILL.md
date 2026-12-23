---
name: untrusted-output
description: How my-term handles what programs print and what users paste - replies, clipboard, links, titles, notifications, images, command marks. Read before touching any of them.
---

# Untrusted output

Whoever wrote the bytes may be an attacker, also on the local machine: `cat` of a downloaded file is enough.

- **Replies** never contain text the program chose. No title report, no screen read-back.
- **Clipboard** (OSC 52): reads never. Writes are off by default; when the user allows them, a notice shows.
- **Links** (OSC 8 and found addresses): `http`, `https`, `mailto`; the real target is shown; only a click
  with the modifier opens one. File paths open in the editor the user chose, passed as an argument, never
  through a shell.
- **Titles and directories** (OSC 0, 2, 7) are plain text, cut in length, without control characters.
- **Notifications** (OSC 9, 777, 99) are limited in number, carry the session's name and never look like
  a message of ours.
- **Command marks** (OSC 133) can be forged. They only affect display and navigation. "Run again" shows
  the command and types it at the prompt; it does not press Enter by itself.
- **Images** are decoded in memory-safe code with limits on bytes, pixels and count. The kitty protocol's
  file and shared memory transfers read only what the user's own program could name, and never delete.
- **Paste**: control characters are removed. Line breaks that would run at once, hidden or direction
  characters and long text are shown first. Bracketed paste cannot be ended from inside the text.

Each rule has a test with hostile input in `tests/corpus/`.
