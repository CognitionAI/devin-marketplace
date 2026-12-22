# 3D assets

Find out where the model will load. Check accepted formats, units, up axis,
pivot, triangle and texture limits, and whether materials or a rig are needed.
Do not promise animation or rigging from a static mesh endpoint.

- **Text to 3D:** specify one object, its silhouette, proportions, visible
  details and materials. Example: "Low-poly brass desk lamp, broad circular
  base, bent arm, bell-shaped green enamel shade, no desk or surroundings."
- **Image to 3D:** prefer a clear three-quarter view of the entire object
  against a plain background. If the model accepts multiple views, match
  orientation labels to the schema and use the same object in each view.
  Do not buy extra reference renders without including them in the quote.
- **Settings:** check the live schema for face count, texture generation,
  materials and output formats. A target face count is not a measured triangle
  count. Use `submit_job` and keep the job IDs.

Download the mesh, not just its preview. Keep material and texture files
together with their relative paths. Prefer a self-contained GLB when supported
by the target. Open the actual asset in a compatible viewer or engine and
orbit it: check the back and underside, missing textures, flipped normals,
scale and origin. Verify the exported size and geometry budget if measurable.
