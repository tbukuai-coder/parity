# PARITY

A minimalist black-and-white shape puzzle, inspired by [VOI](https://store.steampowered.com/app/508600/VOI/) (gamebra.in, 2016). Single-file HTML, zero dependencies, no build step — just open `index.html` in a browser (desktop or mobile).

## How to play

Drag the black shapes around the play area. Where an **even** number of shapes overlap, the region cancels to **white**; **odd** coverage stays **black** (an XOR of the shapes). Arrange the pieces so the resulting silhouette matches the **target** shown at the top. Position on screen doesn't matter — only the figure itself.

15 levels, escalating from a two-square overlap to four-piece compositions (concentric rings, hourglass, window, face). Progress is saved in `localStorage`; solved levels unlock the `›` button. `↺` re-scatters the current level, `♪` toggles sound.

## Implementation notes

- **XOR rendering:** each shape is filled onto a transparent offscreen canvas with `globalCompositeOperation: 'xor'` — odd coverage ends opaque, even coverage cancels. The result is composited over the paper background.
- **Win detection is translation-invariant:** player and target patterns are rendered at 1/4 scale, alpha-binarized, their ink bounding boxes aligned, and compared pixel-by-pixel (<1.2% mismatch wins). Any arrangement producing the target figure counts, not just the authored one.
- **Grid snapping:** pieces snap to a 20px grid and all target coordinates sit on that grid, so an exact match is always reachable (20 world px = 5 comparison px, so a correct solution aligns pixel-perfect regardless of where it's built).
- **Levels** are data: a name plus `[shape, x, y]` triples (the solution arrangement, which also renders the target). Shape factories: square, rect, up/down triangle, diamond, circle. Start positions are scattered with a seeded PRNG (deterministic per level, re-scattered if accidentally pre-solved).
- Sound is a few WebAudio sine blips; no assets of any kind.

## Level list

Bands · Vesica · Frame · Cross · Corners · Triplet · Pinwheel · Ring · Cabin · Bullseye · Window · Hourglass · Stairs · Face · Totem
