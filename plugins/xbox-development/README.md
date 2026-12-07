# Build for Xbox with Devin

Bringing your game to Xbox? Devin can help you set up Microsoft's Xbox CLI and Game Development Kit (GDK), get your first build running, and work through controller, sandbox, and performance issues. If you're starting on Windows PC, you can use the public GDK while you explore the console path.

## Get started with ID@Xbox

If you're new to Xbox console development, start with Microsoft's [ID@Xbox program](https://developer.microsoft.com/en-us/games/publish/id/welcome). Ask your Cognition contact for an introduction to our Xbox contacts. We can help you reach the right team and ask whether Xbox can expedite your application. Microsoft runs ID@Xbox and decides eligibility, approval, and timing.

Once you're approved, complete Microsoft's NDA and partner onboarding as directed. A personal Microsoft account, Xbox CLI sign-in, and access to the public PC GDK do not grant console SDK access.

## Get the console SDK (GDKX)

1. Ask your studio's Partner Center owner to add your work account to the right Microsoft Entra tenant.
2. Ask your Microsoft Xbox representative to enable [Secure Xbox Downloads](https://aka.ms/gdkdl). Partner Center membership alone doesn't grant download access.
3. Use your authorized work account to download the GDKX edition your project or engine requires. If access is denied, see [Microsoft's secure-resource guide](https://learn.microsoft.com/gaming/gdk/docs/gdk-dev/development-downloads/access-resources). Keep the SDK and NDA documentation out of the game repo and plugin.

## Install from the ZIP

In [Customize → Plugins](https://app.devin.ai/customize), choose **Add plugin → Upload .zip** and use your personal scope. Start a new Devin session after installing. For the Devin CLI, extract the ZIP into its own directory and run `devin plugins install --local ./xbox-development` from its parent.

## Try it on your game

| Skill | Try asking Devin |
| --- | --- |
| `/xbox-development:setup` | “I'm bringing my game to Xbox. What can I set up and test today?” |
| `/xbox-development:build-and-test` | “Build my game's Windows GDK debug target and test controller input.” |
| `/xbox-development:sandbox` | “Check why this test PC is not seeing our development sandbox. Don't change it.” |
| `/xbox-development:troubleshoot` | “My game builds on a Windows VM but can't see a controller. What can I actually verify here?” |
| `/xbox-development:demo-clips` | “Make a gameplay-first portrait clip and a separate Xbox CLI proof cut.” |

Console builds require GDKX and a supported Windows development environment. Xbox CLI PC sandbox commands run only on Windows. Without an Xbox account or Windows build host, Devin can still inspect the project and identify what to test next.

This is a Devin plugin from Cognition, not an Xbox or Microsoft product. It doesn't bundle tools, grant permissions, or publish your game.
