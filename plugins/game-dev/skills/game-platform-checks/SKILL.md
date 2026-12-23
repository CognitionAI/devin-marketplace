---
name: game-platform-checks
description: "Use before handing over, embedding, exporting, or porting a game to a specific target: a web game in an iframe or single HTML file, Three.js, a Godot web export, Unity, Unreal, Roblox, Xbox, iOS, or Android. Lists the checks and known pitfalls for each target."
---

# Game platform checks

Run the checks for the target before calling a build playable there. A build, export, or compile is not proof the game runs; say which checks you ran and which you did not. Read the target's current SDK documentation and submission rules before adapting a game to it, since these change.

## Web games, embedded or single file

- **Storage:** A sandboxed frame can have an opaque origin where storage throws. Catch the failure and fall back to memory, and test score reload on a normal origin separately.
- **Scores:** Save a best score only for a completed run. Test a loss, a restart mid-run, then another loss.
- **Self-contained:** When the game ships as one HTML file, inline every dependency and make no network requests.
- **Cheap defaults:** An embedded frame may not carry query settings, so the shipping defaults must hold frame rate on their own. Supersampling above 1× can cost a third of the frame rate.
- **Screen sizes:** Test a landscape desktop size such as 1280 × 720 and a portrait phone size such as 390 × 844. Resize the canvas to the frame, keep the HUD and play objects visible in portrait, and check the title, gameplay, and overlays.
- **Touch:** Show touch controls on wide touch screens too. A second finger must not take over the first finger's target, and hidden controls must not intercept taps.
- **Focus and keys:** A frame may need a click before it receives keys, and Space or Enter may activate a focused button. Once the game has focus, game keys must not activate HUD controls.
- **Drag input:** Use coalesced pointer samples and elapsed time when measuring drag speed.
- **Timers:** Run timers and drains on capped simulation time, so a hitch or a background tab does not change the result.
- **Audio and weight:** Unlock audio on a user tap, and keep asset weight small enough for phone loads.
- **Title screen:** Take a title screenshot before Play; warm-up can show a gameplay overlay on the title.

## Testing rendering

- Software rendering such as SwiftShader is for functional checks only. It can lose context or render detail differently, so compare looks and frame times on a real GPU.
- Screen recording on a small machine adds hitches. Measure frame times without recording.
- On software rendering, a layered 2D HUD can corrupt a page screenshot; capture the WebGL canvas when diagnosing it.
- Line-ending conversion can change the hash of a committed HTML build. Preserve the export bytes.

## Godot web export

- Use the Compatibility renderer with threads off, and embed WASM and PCK in one HTML file when the game must run offline.
- Do not assume service workers, storage, or cross-origin isolation for `SharedArrayBuffer` in an embedded frame.
- Avoid fixed-aspect letterboxing, which can leave most of a portrait frame black, and implement touch controls.
- `Label3D` is a billboard; use text meshes when geometry is needed.
- Test lighting, tone mapping, antialiasing, and collision in the exported game, not only in the editor.

## Unity

Match the Unity and SDK versions, check the render pipeline, scale UI for portrait and landscape, and test a target build rather than only Play Mode.

## Unreal

Check the supported runtime, GPU detection, and editor launch before promising a build. Output from another tool such as Blender is not Unreal build or launch proof.

## Roblox

Handle touch and keyboard input, screen insets, and aspect changes. Check UI in the Studio device emulator, and have a person play in the Roblox client on the target hardware.

## Xbox

Browser games tested on Windows are not a console or SDK run. Compare performance on an actual 1920 × 1080 viewport at 1×, and require a build with the platform's own tools and a test on a console.

## iOS

Build on macOS with the correct signing setup. Check safe areas, rotation, audio focus, and a run on a physical device.

## Android

Check the SDK and signing, different aspect ratios and system bars, back and navigation behavior, and play on a real device.
