---
name: qml-controls
description: my-term's own controls and design tokens - Theme, states, accessibility, keyboard. Read before writing QML.
---

# Controls and Theme

- `app/qml/Theme.qml` holds every token of `docs/DESIGN.md`; a test compares the two. Views use only
  `Theme` and `Controls/`; no inline colour, size, font or duration.
- Controls are built on `QtQuick.Templates` or `Item`, with all visible parts ours.
- States: normal, hover, pressed, keyboard focus, disabled, selected; dark, light and high contrast.
- `Accessible.role` and `name` on every control; Space and Enter work; a click does not move the focus
  away from the terminal unless the control takes text.
- Text goes through `Label`, always plain text.
- After closing a menu, palette or dialog, the focus returns to the terminal it came from.
- Motion is short, never delays input, and stops when the system asks for reduced motion.
