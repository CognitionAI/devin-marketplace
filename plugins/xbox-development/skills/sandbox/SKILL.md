---
name: sandbox
description: Diagnose Xbox Partner Center title and sandbox selection, check a Windows test PC's active sandbox, or plan an approved sandbox switch.
---

# Diagnose Xbox development sandboxes

1. Run `xbox --version`, `xbox --skill`, and the relevant `xbox help <command>`. Use [Microsoft's CLI agent guide](https://github.com/xbox/cli/blob/main/docs/cli-for-agents.md) and [safety reference](https://github.com/xbox/cli/blob/main/docs/safety.md) if you need details. Commands can differ by release; never guess flags. The approval requirements below still apply.
2. Distinguish the **sandbox available to the authorized seller** from the **sandbox active on the local Windows PC**. For Partner Center, check `xbox auth status --output json-compact`; don't echo account identifiers in chat. If necessary, have the authorized user run `xbox auth login` in their browser. Use `xbox seller list` to discover available sellers when none is known. Use the confirmed seller ID explicitly, rather than relying on persisted CLI context. Replace `SELLER_ID` with the confirmed ID:

   ```text
   xbox game list --seller-id SELLER_ID --output json-compact --no-input
   xbox sandbox list --seller-id SELLER_ID --output json-compact --no-input
   ```

   Match the returned game and sandbox to the user's target. Never use someone else's stored credentials.
3. On a supported Windows test PC, use `xbox pc sandbox get` to read the PC-wide setting. If `XblPCSandbox.exe` is missing, follow the [PC Sandbox Switcher setup](https://learn.microsoft.com/gaming/gdk/docs/tools/tools-services/live-pc-sandbox-switcher) for that CLI version. If the tool reports a Gaming Services error, check the documented prerequisites and use a supported Windows client if the server VM cannot run them. On Linux or macOS, do not run `xbox pc` commands.
4. Default to diagnosis. If a switch is requested, show the exact PC, current and requested sandbox, all-users impact and rollback before asking for explicit approval. Only then follow the installed Windows tool's documented switch flow. Never bypass its prompts or elevate on the user's behalf. Verify the active sandbox again after any authorized change.
5. Don't create sandboxes or test accounts, modify PlayFab or Xbox services state, submit builds, or publish configurations or playtests as part of diagnosis. Report what was checked and what remains unverified. Redact tokens, test-account credentials and player data.

## Distinguish two Windows failures

| Read-only check reports | What to do |
| --- | --- |
| `XblPCSandbox.exe` was not found | The CLI hasn't reached the local sandbox tool. Follow the supported PC Sandbox Switcher setup, then rerun the read-only check. |
| `0x80131509` with a Gaming Services error | In one Windows Server 2022 VM, Gaming Services was installed but would not start. Capture the full message and service state; the code alone doesn't establish the cause. Retest on a supported Windows client. Don't treat a successful `xbox info` or an auth retry as a fix. |
