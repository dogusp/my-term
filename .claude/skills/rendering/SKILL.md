---
name: rendering
description: How my-term's terminal area is drawn and how latency, throughput, memory and power are measured. Read before changing crates/render or making any statement about speed.
---

# Rendering and measuring

## Drawing
- Only changed rows are uploaded; an idle terminal draws nothing, apart from a blinking cursor.
- Input is answered in the next possible frame; heavy output never delays a key.
- Cells snap to whole device pixels at every scale, so box drawing has no gaps.
- Command lines and results are an overlay: they change neither columns nor rows.
- Losing the GPU device recreates everything from the grid.

## Measuring
Only the main session measures, on a finished build, with nothing else compiling.
- **Latency**: from key to changed pixel, on the real screen and compositor, keys only into our own window,
  many samples, median and p99, with the compositor and refresh rate named. Compare terminals only on the
  same machine in the same session.
- **Throughput**: instructions per byte beside wall time; the owner's machine is often busy, and wall time
  alone misled before (my-cm, 2026-12-22).
- **Memory and power**: idle, after a million lines, and with ten sessions.
- Write down machine, versions, settings and command, so anyone can repeat it. A result that does not
  flatter us is kept too.
- A measurement answers a question named in advance. No benchmark rounds without one.
