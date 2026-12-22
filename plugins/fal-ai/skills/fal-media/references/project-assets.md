# Assets for an existing project

## Start at the point of use

Inspect the component, scene or asset loader and a working neighboring asset.
Check how it is imported, its displayed size, aspect ratio, crop, transparency,
format and file size. Look for existing art direction in the palette, type,
line weight and lighting. Derive these locally; never send the repository to fal.

Turn that into a short visual brief. For example, a hero with live text on the
left might need "matte orange kettle on the right third, pale blue wall, soft
shadow, empty left half, no text". Check the mobile crop too. If it cuts off
the subject, try adjusting the focal point locally before buying another image.

## Keep a set consistent

1. Separate constants (subject, proportions, palette, camera, light) from the
   one change per variation. Keep the same model and settings where practical.
2. Check one proof at the actual display size. For a style decision, show it
   to the user before producing the set. Reuse the approved original as the
   reference for each variation, not the previous variation. A seed alone
   does not preserve identity across models or settings.
3. Compare the set side by side at the same scale. Fix outliers individually.
   For reproducibility, keep the model ID, non-sensitive settings, seed if
   supported and local reference names. Omit signed URLs and private prompts.

## Deliver in context

- Keep an original and derive crops, responsive sizes, poster frames or audio
  encodings locally. Match the project's pipeline rather than adding a new one.
  Keep exact logos and UI text as separate local layers whenever possible.
- If the user asked for files only, return the files without editing the app.
  For integration, follow existing naming and import conventions, reference
  local assets rather than expiring fal URLs, and preserve accessibility text.
- Run the relevant build or asset checks. Inspect the actual screen at narrow
  and wide widths or load the asset in its target scene. Check for clipping,
  illegible overlays, missing files and playback errors. Report what you tested
  and any checks that still need the user's device or engine.
