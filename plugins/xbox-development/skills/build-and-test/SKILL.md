---
name: build-and-test
description: Build and smoke-test a Windows GDK or Xbox console game, investigate build failures, and prepare a local test package.
---

# Build and test the game

1. Identify the exact target, engine, SDK edition, architecture and configuration from the repo and CI. Run the repo's supported build command from its supported Windows environment. The Xbox CLI is not a game compiler or packager. On an incompatible host, inspect build configuration and run available portable tests; label the target build unverified.
2. Use the repo's existing engine build command, CMake preset or Visual Studio solution configuration. With MSBuild, derive the solution, configuration and platform from the solution or the known-good CI job; do not guess `Gaming.Desktop.x64` versus `x64` or change SDK versions to get a build to pass. Diagnose the first actionable error. If the issue is missing headers, libs, runtime DLLs or a NuGet restore, report the specific dependency and compare the expected edition, architecture and runtime layout against [the GDK install guide](https://github.com/microsoft/GDK#installation).
3. If the build succeeds, launch the matching build on the supported target. Check startup and runtime initialization, controller connect/disconnect, and any requested sign-in, save/load or suspend/resume behavior. If input or Gaming Services fails on a server VM, verify on supported Windows client or console hardware; keyboard input alone is not controller validation. Console deployment or devkit configuration requires the owner to approve the exact development device and title before the action.
4. If asked for a local package, inspect `MicrosoftGame.config` and compare executable, identity and version to the repo's known-good config. Use the repo's packaging command or the installed GDK's `MakePkg` help for the target and package type. Use the [MakePkg documentation](https://learn.microsoft.com/gaming/gdk/docs/features/common/packaging/deployment/makepkg), keep packages and signing material out of git, and never print or copy signing key material. Packaging locally is not submission, publishing, or certification.
5. Report the command and configuration used, artifact location if any, runtime checks passed or skipped, and the first actionable blocker. Do not claim a build, deployment or certification succeeded without observing it.

For VM-specific input, graphics and capture failures, use the [troubleshooting playbook](../troubleshoot/SKILL.md).
