---
name: pulse
description: Opens Project Pulse in the side pane to display the live Git status of your local repositories.
---

# Open Project Pulse

When the user invokes `/pulse` or asks to open Project Pulse:

1. Call the MCP tool `open_project_pulse` on server `project-pulse_pulse` with `{}` using `call_mcp_tool`.
2. Briefly confirm that Project Pulse is open in the side pane (only summarize repository changes if the user also asked for them).
