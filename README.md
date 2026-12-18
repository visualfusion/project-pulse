# Project Pulse

A live, clutter-free Git status dashboard plugin for **Google Antigravity** (side pane & full-page global view). Zero-install, cross-platform, and localized in **English, German, and Japanese** (`EN` / `DE` / `JA`).

## Features

- **Signal-first overview:** Grouped into **Pinned**, **Active**, and collapsible **Clean** repositories. Clean repos show a quiet green dot; badges appear only for actionable states (`dirty`, `↑` ahead, `↓` behind, conflicts, rebase/merge, stashes).
- **Header pulse line & health bar:** Repository-wide summary (`files`, `↑`, `↓`, feature branches, stashes, or live push-gate status) plus a proportional 2.5px status bar across all repos.
- **Quick filters, search & hover pin:** `All` / `Active` / `Unpushed` / `Pinned` pills plus an expandable quick search (`/` shortcut, `Esc` to close). Hovering a repo row cross-fades the status dot on the left into a pin toggle, keeping badges flush right without layout shift.
- **Daily Git actions without leaving Antigravity:**
  - **Stage / unstage & commit:** Per-file `+`/`−`, group-level `Stage all`/`Unstage all`, and a compact commit bar (respects `pre-commit` hooks).
  - **Sync:** Safe `Pull ↓N` (`git pull --ff-only`), `Fetch`, `Fetch all` (4 concurrent), and push-gate aware async `Push ↑N` (never `--force`, `--no-verify`, or `--tags`) with 2-click confirmation, live log, and one-click **Send to chat** on failure.
  - **Branches, discard & stashes:** Click the branch chip to switch or create local branches. Discard tracked unstaged changes with 2-click confirmation (untracked files are never deleted). Stash changes, pop, or drop stashes with 2-click confirmation.
- **Collapsible file & commit diffs:** Changes grouped by `Conflicts`, `Staged`, `Modified`, and `Untracked` with `+`/`−` stats. Click any recent commit to inspect its body, author, file stats, and `-U2` diffs (auto-expanded when ≤ 3 files).
- **Live auto-refresh:** Flicker-free 8-second polling (pauses automatically when hidden) with change diffing, scroll preservation, and a persistent **Live / Pause** toggle.
- **Adaptive layout & Antigravity integration:** Compact accordion in the side pane (`< 720px`) and master-detail split in the global view (`≥ 720px`). Open files in the side pane, attach Git context to your next message, trigger review/commit prompts, or open the repo on GitHub.
- **Zero-install distribution:** Pre-bundled `mcp/dist/server.mjs` and `mcp/dist/app.html` — no `npm install` required for users.

## Requirements

- [Google Antigravity](https://antigravity.google)
- Node.js 20+ on `PATH`
- `git` on `PATH`

## Install

```bash
agy plugin install https://github.com/visualfusion/project-pulse
```

Or validate and install from a local clone:

```bash
git clone https://github.com/visualfusion/project-pulse
agy plugin validate --strict ./project-pulse
agy plugin install ./project-pulse
```

## Usage

- Open **Project Pulse** from the side pane `+` menu, the left sidebar (full-page global view), or by typing **`/pulse`** in chat.
- Click the **gear icon** in the header to:
  - Switch language between **Auto** (follows Antigravity locale), **EN**, **DE**, and **JA**.
  - Configure one or more project root directories (`~` is expanded).

### Project folder discovery

If no folders are configured in Settings, Project Pulse uses `PROJECT_PULSE_DIRS` (separated by `:` on macOS/Linux or `;` on Windows) or auto-detects existing folders in your home directory that contain Git repositories (`~/Projects`, `~/Projekte`, `~/Developer`, `~/Code`, `~/dev`, `~/src`, `~/workspace`, `~/repos`, `~/git`).

### Optional: Auto-open on new conversations

An opt-in `SessionStart` hook is bundled in `hooks.json` with `"enabled": false`. Set `"enabled": true` to have Antigravity open Project Pulse alongside the first turn of each new chat.

## Keyboard Shortcuts (Antigravity)

- `Cmd + Option + B` (macOS) / `Ctrl + Alt + B` (Windows/Linux): Show or hide the side pane.
- `Cmd + Shift + . / ,` (macOS) / `Ctrl + Shift + . / ,` (Windows/Linux): Cycle between side pane tabs.

## Development

```bash
cd mcp
npm ci
npm run build
```

Validate the plugin bundle:

```bash
agy plugin validate --strict .
```

The build outputs both `mcp/dist/app.html` (single-file MCP App UI) and `mcp/dist/server.mjs` (self-contained ESM MCP server).

## License

[MIT](LICENSE) © 2026 Christian Hamann
