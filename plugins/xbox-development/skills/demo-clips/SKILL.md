---
name: demo-clips
description: Capture, edit, and verify short gameplay demos, including Xbox CLI proof, GPU measurements, and clearly labeled simulated platforms.
---

# Make short game demo clips

## Capture one mechanic and its payoff

1. Identify the exact build, platform, hardware, audience and claim to show. Launch and play through the scene independently before automating capture. Record a clean run with the goal, action and first result visible; keep gameplay, terminal proof and any end card as separate takes.
2. For a before/after or two camera angles, reuse the build (unless the build is the variable), seed, inputs and timing. Change only what is being tested. Cut during the action, match motion direction and framing, and hold long enough for the payoff to read. Keep the landing in frame in 2D, the route ahead visible in 3D, and a stable horizon for XR.
3. For an Xbox CLI proof take, use the [official Xbox CLI](https://github.com/xbox/cli/releases), check `xbox --version`, and record actual `xbox info` output with the ASCII Xbox logo when the installed release displays it. Frame the real terminal so text reads on a phone. Do not recreate a missing logo or imply that `xbox info` launches the game, proves sign-in or deploys anything. Show a separate, real launch and gameplay. Check takes for account details, tokens or private paths; do not authenticate, change sandboxes or use restricted tools just to make a clip.

If ANSI escape sequences show up as text, retry in a terminal that supports virtual terminal sequences and record a short test take. A mock terminal or reconstructed output is an illustration, not proof; label it as such or omit it from a proof cut.

## Make distinct cuts

| Cut | Starting runtime | Composition |
| --- | --- | --- |
| Single payoff | 6 seconds | Start in motion; include proof only if it stays readable. |
| Gameplay-first | 10 seconds | Open on the mechanic and show its result; use a brief proof cutaway after the hook if useful. Start in 9:16 (1080 × 1920). |
| CLI-first proof | 15 seconds | Open with readable Xbox CLI output and ASCII logo, then show the separate launch and gameplay. Use 16:9 (1920 × 1080) for wide proof. |

Reframe gameplay, terminal text, HUD and captions for each ratio; use 4:5 (1080 × 1350) when the placement calls for it. Keep the target and payoff inside the placement's safe areas, and review muted at phone size. For an opener A/B test, match runtime, gameplay take, audio, captions and placement; the suggested cuts above are not a matched test.

## Label platform and performance evidence

- Label the actual target on screen or in the accompanying caption or index: e.g., “Windows PC with Xbox controller,” “WebXR simulation — no headset,” or “package built — not run on console.” A Windows GDK build, an unsigned package, and a run on Xbox hardware are different results. Claim console or headset testing only after observing a run on that device.
- If showing GPU numbers, distinguish devices detected by the OS from devices the workload actually used. Record the application's renderer or adapter, and sample each relevant GPU's load during the take. On NVIDIA, `nvidia-smi -L` inventories driver-visible devices; `nvidia-smi --query-gpu=index,name,utilization.gpu --format=csv -l 1` samples device-wide utilization each second. Note the sample window and whether a reading is a peak, range or average. Device-wide load alone does not identify the process; corroborate it with the application's adapter and process-level telemetry when available. If use or load wasn't measured, say so; label confirmed software rendering rather than inferring it from a missing reading.
- Separate measured live game FPS, offscreen render settings, and export frame rate. Label upscaled footage when making a resolution claim. A smooth or high-resolution export is not a live benchmark.

## Avoid wasted renders

- **Virtual desktop won't switch to 4K:** Record the terminal at the resolution the display actually supports. If the game offers offscreen capture, render the gameplay natively at 3840 × 2160 and encode it separately. If the CLI take is scaled to fit the master, note “4K gameplay; terminal upscaled” instead of calling the whole cut natively 4K. Check the logo and HUD after scaling.
- **GPU count looks impressive but load is low:** Keep the measured result. Sample during live gameplay, not at the menu or during encoding, and don't reuse a reading from a different run. If also measuring export load, label it separately; a low average while exporting is not evidence of low or high gameplay load.
- **Batch runs out of disk:** Check free space on the actual output drive and export one scene before scaling up. For example, 15 seconds of uncompressed 4K60 BGRA needs about 30 GB before encoding. Stream frames directly to the encoder when supported, or render in bounded batches. Verify final exports and uploaded copies before removing only approved, regenerable local intermediates; keep source and irreplaceable takes.

## Verify and hand off

Full-decode every export with `ffmpeg -v error -xerror -i clip.mp4 -f null -`. Use `ffprobe` to confirm dimensions, duration, frame rate and expected streams. Watch the opener, proof and payoff at phone size; check caption legibility and overlapping HUD. Deliver a shortlist and an index with cut names, dimensions, runtimes, platform and measurement state. Use only cleared assets and get approval before publishing. If comparing results, keep watch/hold, replies and tagged clicks separate; sparse or unequal exposure is inconclusive.
