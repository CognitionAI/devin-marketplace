---
name: build-a-game
description: "Use for any game development task, on any engine or platform: making or prototyping a game (e.g. 'make me a tower defense game', 'build a game like this reference'), or changing an existing one (mechanics, levels, game feel, art, audio, controls, playtesting). Also use when the repository is a game project (Unity, Unreal, Godot, Roblox, Phaser, Three.js, pygame). Gets a playable build in front of the user fast: decide reversible choices yourself, build to their references, play and review your own build, then suggest next steps that fit the stage the game is in."
---

# Build a game

The user wants to play something, not answer a questionnaire. Get a playable build to them quickly, then improve it from what they say after playing.

## Ask less, decide more

- If the user described the game or sent a reference for it, ask nothing before the first build.
- If they gave neither, ask one question: the concept, with three to six original options and your recommendation first. If they skip, use your recommendation.
- Every other choice is yours: setting, art style, controls, camera, scope, engine, and what would make a player play twice. Tell the user what you chose in one line and change it after they play.
- Ask for the platform only if you cannot tell it from what they said. With no signal, build for the web, since it runs everywhere and ports later.
- Still ask before spending the user's money, publishing or sharing anything, touching player saves or data, or doing something that cannot be undone.
- Hold every offer the first build does not need, such as a rename, extra setup, a port, or a starter kit, until they have played.

## References

- Use every reference the user gave, including pages and games they linked, before asking for another. If a link cannot be opened, say so in one line and build from the rest.
- Three references are enough if each has one job: one for the moves, one for the world and its light, one for the character.
- With no references, do not build from the brief alone: find or generate a few, start from your pick, and show them so the user can change it.
- When a reference is a clip, pull still frames and measure them: palette, camera angle and distance, hero height as a share of the screen, and the effects on screen.
- References set the style bar. Do not copy another product's names, characters, or art.

## The first build

1. Write a short brief for yourself: core loop, content scope such as the number of levels or waves, input (touch, keyboard, controller), target platform, and aspect ratios. Do not wait for the user to confirm it.
2. Keep the content scope small, so spare effort goes into feel and polish instead of more content.
3. State the finish to aim for in plain words, with numbers taken from the reference where they matter: hero size on screen, camera distance, scenery in front of and behind the play area.
4. Add a few named test scenes and a small state readout early, so you can return to the same moment and view after each fix.
5. Stop at the first playable build unless the user asked for more time, and hand it over with a screenshot and how to play it.

## Play and review your own build

Before handing over any build:

1. Play it with real input, not only by reading the code or running tests.
2. Take gameplay screenshots and a short recording, with sound where you can.
3. Compare them with the references for feel, timing, animation, music, and sound effects. For a clip reference, compare frames of your recording beside frames of the clip: speed, weight, and what happens on a hit.
4. List the largest gaps, fix them, and replay. When a fix has more than one candidate, capture each and compare them side by side.
5. A build with no defects that looks plainer than the reference is not done.

Say what you ran and what you did not. A build or compile is not a playtest, and a platform counts as running only when you have seen the game played there.

## Suggest next steps for the stage the game is in

With each build the user plays, suggest up to three next steps, your pick first:

- **After a first playable:** what would make the core loop feel better.
- **Once the loop is fun:** content, art, and audio.
- **Once it holds up in a playtest:** performance, the target platform's SDK and rules, and release.

Do not suggest a later stage's work while an earlier stage is unfinished, and do not repeat a suggestion the user passed over.

## Placeholder assets

Use only public domain or CC0 placeholder assets, and read the license on the asset's own source page. Keep a manifest of each file's path, source, and license, and tell the user which placeholders remain before any release.

## One game, several platforms

When the game is meant for several platforms, keep one game with a thin shell per platform. Put rules, tuning, and input bindings in one spec file that every platform reads, with a build check that fails when a platform drifts from it. Build the web game first, wrap it where a wrapper runs, and rebuild natively where the web game cannot run. Read the current SDK documentation and submission rules of each target before adapting to it. Keep a status table with one row per platform.
