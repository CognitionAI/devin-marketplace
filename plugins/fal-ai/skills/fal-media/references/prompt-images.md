# Image prompts

Describe what is visible. Replace praise such as "stunning" with facts such as
"overcast daylight, brushed aluminum, 50mm lens".

```text
Scene: place, time of day, light
Subject: who or what, and the action
Details: materials, colors, camera angle
Use: product photo, app icon, poster
Limits: what must not appear or change
```

- **Exact text or logos:** use local type or the original mark when it must be
  pixel-perfect. Leave space in the composition. For text that belongs inside
  the scene, quote it, give its position and style, and check every character.
- **Edits:** write "Change: ..." and "Keep: ..." as separate lines. List the face,
  pose, framing, and light under Keep if they must stay.
- **Several inputs:** give each one a role, for example "Image 1: the scene to
  keep. Image 2: the jacket to use."
- **Shape:** set the aspect ratio in the model's input field, not in the prompt.
- **Cutouts:** check for a real alpha channel and inspect hair, outlines and
  shadows against both dark and light backgrounds before exporting.
- **Input for 3D:** one whole object on a plain background, with even light.
