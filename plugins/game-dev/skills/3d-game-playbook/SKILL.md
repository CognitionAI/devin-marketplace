---
name: 3d-game-playbook
description: "Use when building or fixing a 3D game or interactive 3D scene (Three.js, React Three Fiber, Babylon.js, Godot, Unity, Unreal): choosing a starting template and stack, camera, input, physics timestep, performance budget, and making a flat-looking scene look natural with lighting and materials."
---

# 3D game playbook

General practice for any game or scene the player moves through or manipulates in 3D. The user's own direction wins over any default here.

## Starting points

Each names the camera, the controls, the loop, and the first thing to prove. Build original worlds on top.

- **Third-person explorer:** Follow camera with collision, move and jump, one interact button. Loop: explore, find, unlock. Prove first: the camera never clips through a wall or loses the character.
- **First-person walkaround:** Pointer-lock look on desktop, look pad on touch, interact by looking at a target. Loop: look, approach, use. Prove first: look sensitivity and invert-Y work, and Escape always frees the pointer.
- **Diorama or orbit viewer:** Orbit, zoom, and pan around one dense scene with clickable hotspots. Loop: spot, tap, reveal. Prove first: zoom and pan limits keep the scene in frame on a phone.
- **Runner or vehicle:** Forward motion with steering, a chase camera, and speed-based field of view. Loop: dodge, collect, go faster. Prove first: steering feels the same at 30 and 60 FPS.
- **Top-down arena:** Fixed high camera, twin-stick or click-to-move, waves of targets. Loop: move, hit, survive. Prove first: the player can read their character and every threat at the smallest supported screen.
- **Physics toy:** Grab, throw, and stack rigid bodies in one room. Loop: try, watch, retry. Prove first: objects settle and do not tunnel through the floor when thrown hard.

## Stack by target

Pick one stack per target. Check each library's current version, license, and bundle size before adding it, and add none the game does not use.

- **Web, single file:** Three.js for rendering; Rapier or cannon-es for physics; glTF/GLB assets with Draco or Meshopt geometry and KTX2 textures where the loader is bundled.
- **Web, inside a React app:** React Three Fiber with drei helpers, so the scene shares state with the app's UI.
- **Web, batteries included:** Babylon.js when built-in physics, GUI, and an inspector matter more than the smallest bundle.
- **Godot 4:** `CharacterBody3D` for characters, Jolt physics for rigid bodies where the engine version offers it, and the Compatibility renderer for web exports.
- **Unity:** URP, Cinemachine for cameras, and the Input System package for rebindable keyboard, touch, and controller input.
- **Unreal:** Start from the First Person or Third Person template project, with Enhanced Input and Chaos physics.

## Practices

- **Scale and axes:** Use the engine's native unit: one unit is one meter in Three.js, Godot, and Unity, and one centimeter in Unreal. Model at real-world size. Fix the up and forward axes at the start and convert assets on import, not in gameplay code.
- **Simulation:** Step gameplay and physics on a fixed timestep and interpolate rendering between steps. Cap the catch-up after a hitch or a background tab.
- **Camera:** Collide the camera with the world, smooth it by elapsed time rather than per frame, and keep the character and the next goal in frame. Check extreme poses: against a wall, under a ceiling, and on a slope.
- **Input:** Support keyboard and mouse, touch, and controller from one action map. Offer sensitivity, invert-Y, and rebinding. Show the prompt for the device the player last used.
- **Interaction:** One interact action. Find the target with a raycast or a short-range overlap, highlight it, and show a prompt before the player presses. Answer every press within about a tenth of a second, including a "can't do that" response.
- **Feel:** Add coyote time and input buffering to jumps, ease camera and UI motion, and use short hit pauses and camera shake for impacts. Offer a reduce-motion setting that turns shake and field-of-view kicks off.
- **Performance budget:** Set a frame-time target and a draw-call, triangle, and texture-memory budget per target device before art starts. Instance repeated meshes, use levels of detail, compress textures, and cap the device pixel ratio. Measure on a real GPU without recording.
- **Lighting and color:** One shadow-casting key light, an environment map for fill, and baked or static lighting where the scene allows. Set the output color space and tone mapping once and review them in the running game, not in the modeling tool.
- **Assets:** Keep a manifest with each model's source, license, triangle count, and texture sizes. Apply transforms and name animation clips before export. In Three.js, bind and play GLB clips with an `AnimationMixer`; an embedded clip alone does not animate a character.
- **Readability and comfort:** Keep interactive objects distinguishable by shape and value, not color alone. Avoid forced camera rolls and rapid field-of-view changes, and keep the horizon stable in first person.
- **Proof:** Before calling a 3D build playable, record a walk through the whole loop with real input and take a frame-time reading on the target.

## When a Three.js scene looks flat

Pick only what suits the look the user asked for, and skip it for a flat or stylized look. The numbers are starting points; the performance budget wins. When the device cannot hold its frame time, drop reflections, larger shadow maps, and extra lights first.

- **Baseline:** Cap the device pixel ratio at about 1.5 to 2, use soft shadows from a 1024 to 2048 shadow map, and tune shadow bias until there is no acne or peter-panning. An environment map built in code, from a canvas or a small shader scene, needs no network request.
- **Light that moves:** Raising exposure or adding a static rim light does not read as lighting. Sweep the key light's position, intensity, and color temperature over time or with play state, so light and shadow bands visibly cross a surface. Drive event lights from where the event happens, with a small pool of point lights that snap to it and fade out, instead of flashing the whole frame.
- **Storms and dark moods:** Do not darken the scene with a flat full-screen overlay. Cool and dim the key, raise the rim and fill, and keep any vignette to the edges so cues stay bright.
- **Surfaces:** Replace flat single-color materials with procedural maps drawn to a canvas or data texture: grain, fibers, specks, streaks, or wear, plus a bump map and varied roughness. Mark color maps as sRGB and leave bump, roughness, and normal maps linear. Give the noise its own seeded generator, not global `Math.random()`, which Three.js also uses for IDs.
- **Reflections:** For a wet or polished floor, render a half-resolution planar mirror and let smoother patches reflect more. During the mirror pass, hide moving foreground and translucent effects and pause shadow-map updates.
- **Hero character:** Keep the character's own textures. Light it from a neutral key so colored world flashes do not recolor it, and check that it still casts a grounded shadow with no dark halo.
- **Checks on the final file:** Stills of the title, play, and a lighting peak in landscape and portrait. Two moments that show light or shadow crossing a surface. Small and late obstacles stay readable under the brightest glare and the darkest moment.

## Working toward a target image

For high visual fidelity, work toward one target image: the user's, or one generated as an in-game screenshot starting from a screenshot of the current build. After each pass, compare the live screenshot with the target and score composition (0-3), lighting (0-3), materials (0-3), and details (0-1), listing every gap with what to change. Repeat until the score is 8 or more at the target frame rate. If the score has not risen a full point in two rounds, rework the approach instead of tweaking.
