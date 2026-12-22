# Game assets

Use the game's loader and an existing asset as the specification. Check the
camera angle, art scale, pivot, frame size, animation order, timing, padding
and format. Do not change the loader or hitboxes to hide a bad export.

## Sprites and animation

Start with one pose. For example: "Small copper wind-up beetle facing right,
side view, six short legs, two-pixel dark outline, four-color palette, no
ground shadow." Check the silhouette at game size. Use that proof for the
other poses, keeping the camera, scale and foot position fixed.

Generate the art, not the grid. Align individual frames on equal transparent
canvases locally. Check actual alpha against light and dark backgrounds;
a painted checkerboard is not transparency. Use nearest-neighbor resizing
for pixel art. Keep the same pivot instead of trimming each pose independently.

Example: eight 64x64 RGBA frames in row-major order. Verify that
`walk-00.png` through `walk-07.png` exist with no gaps and have the same
dimensions. With FFmpeg installed, pack them into a new 256x128 sheet:

```bash
ffmpeg -n -start_number 0 -i 'walk-%02d.png' \
  -vf 'format=rgba,tile=4x2:nb_frames=8' -frames:v 1 -update 1 walk.png
```

Check every cell, not just the sheet dimensions. Play two cycles at game speed.
Look for empty frames, foot sliding, clipping and a jump at the loop boundary.
Use the engine's atlas packer instead if it requires gutters or metadata.

## Other assets

- **Tiles:** repeat a tile in a 3x3 grid. Inspect seams, then pan the actual
  camera to catch texture bleeding. Match edge padding to the sampler.
- **Effects and music:** preview sound effects at the game's repeat rate.
  For a loop, listen across the join twice and check for clicks or silence
  introduced by the delivery codec.
- **3D props:** follow the [3D guide](prompt-3d.md). Check scale and pivot
  beside an existing prop, and check materials under the game's lighting.
