# my-term design

Status (2026-12-23): the owner approved the first round and chose **B, with C's pane opened on demand**. The
second round and icon 2 are approved too. The third round follows that look; the owner reviews it when
they like, and nothing waits for it. The drawings are on the owner's private design canvas
("my-term design").

## Directions

| | Idea | For | Against |
| --- | --- | --- | --- |
| A Quiet | only a small mark beside each prompt | closest to a classic terminal | time and exit code are hidden; needs a gutter |
| **B Ledger** (chosen) | a hairline per command; outcome, duration and time at the end of its line | every result readable at a glance, no width taken | a little more on screen |
| C Sessions rail | sessions grouped by folder in a side pane, B's lines inside | best with many sessions | 264 px of width; tabs are less familiar this way |

B is the window; C's rail is a pane that can be opened. While it is open it takes the place of the tabs.

## Screens

**Approved:** main window in A, B and C; command palette; find with the command pinned on top; split panes with a
full-screen program; light; closing the window while something runs; opening again; checking a paste;
appearance settings; macOS; Windows 11 with the shell menu.

**Approved, second round:** the chosen window with the pane open and failures in the scroll bar;
notifications; first start; narrow window; pointing at a command (copy, fold, compare, run again); two runs
compared; picking by letter; history search; workspaces; drop-down terminal; presenting with secrets
hidden; the app icon (2, "Prompt").

**Third round, drawn in the approved look:** settings for text, shells, sessions, keyboard (with a clash),
clipboard and links, remote hosts; the main menu and the menu on a selection; links and pictures; shell
integration not working; a session whose host crashed; high contrast; light versions of the sessions
pane, palette, split, paste check, settings, output actions, opening again and menus.

## Behaviour the new screens promise

- A shortcut that a shell uses (Ctrl+R, Ctrl+C…) can be taken only after a warning.
- Hidden characters in a paste are shown whatever the settings say.
- Programs can never read the clipboard; there is no setting for it.
- A plain click never opens a link. The target is shown on hover.
- A picture over the limits is replaced by a line that says so.
- A crash report stays on the computer and holds no terminal text.
- "Run again" and history put a command at the prompt; the user presses Enter.
- Commands of a workspace file from someone else are shown before they run.
- Hiding secrets is a help, not a guarantee, and the bar says so. The user switches it on: screen sharing
  cannot be detected everywhere.
- History is off until the user turns it on, and stays on the computer.
- The drop-down window needs the compositor's help on Wayland; where that is missing it opens as a normal
  window and says why.

## Rules the drawings follow

- Our interface never changes the grid: lines and results are drawn over it.
- State is never shown by colour alone: check, ring, triangle and bell, each with an accessible name.
- Keys belong to the program in the terminal; ours use Ctrl+Shift (Command on macOS).
- Sentence case, plain words, buttons that say what they do. Nothing smaller than 11 px, text at 4.5:1.
- Neutral greys, one blue accent, Ubuntu Sans and Ubuntu Sans Mono, in the visual language of my-kde.

Tokens are written here with measured contrast in M1, before the first control is built.
