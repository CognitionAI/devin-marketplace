# Video prompts

Write one short, direct sentence for each shot:

```text
[subject and action] in [place], [time of day], [camera move], [light]
```

- **One action and one camera move per shot.** Use plain terms: slow push-in,
  tracking shot, orbit, locked-off, close-up, wide.
- **Image to video:** the image already sets the subject, clothes, and light.
  Describe only the motion, or the model may redraw the scene. Distinguish a
  required first frame from a style reference when selecting the endpoint.
- **Several shots:** list them in order and repeat the character and palette. Use
  the model's shot list field if its schema has one.
- **Edits:** say what changes and what stays, including the motion and camera.
- **Sound:** check the schema for audio. If it is supported, describe the speech,
  effects, and music separately. If not, add sound afterwards.
- **Loops:** match the ending pose and camera to the opening. Check the join in
  motion; an extra copy of the first frame at the end can cause a pause.
- Set the length, aspect ratio, and resolution in the input fields. They usually
  drive the cost, so draft short and small.

For a trailer, map shots to time ranges first. Keep product text, captions,
logos and cuts local so timing or copy changes do not require a new generation.
