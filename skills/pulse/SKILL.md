---
name: pulse
description: Opens ProjectPulse in the side pane to display the live Git status of your local repositories.
---

# Open ProjectPulse

When the user invokes `/pulse` or asks to open ProjectPulse:

1. Call the MCP tool `open_projectpulse` on server `projectpulse_pulse` with `{}` using `call_mcp_tool`.
2. Briefly confirm that ProjectPulse is open in the side pane (only summarize repository changes if the user also asked for them).
