---
name: connect-desk
description: Help the user connect a computer, Android phone or Chrome browser to MCP Desk so Devin can use it. Use when the user asks how to connect a device, or when no desk is available.
---

# Connect a desk to MCP Desk

1. Check which desks are linked to the signed-in account (list_desks, or current_device).
2. If none, tell the user to install the MCP Desk agent on their computer or Android phone, or the MCP Desk Chrome extension in their browser, from https://mcpdesk.ai/, and to sign in with the same account.
3. If the user has a 9-digit desk ID and a 6-digit one-time code, call connect_device with them.
4. Call desk_info to see the access mode, then take a screenshot to confirm the connection works.
5. Always say what you are about to do on the device and stop if the user refuses an approval at the desk.
