# Contributing

Thanks for contributing to Project Pulse.

## Local setup

Requires Node.js 20+ and `git` on `PATH`.

```bash
cd mcp
npm ci
npm run build
```

The build writes both `mcp/dist/app.html` and `mcp/dist/server.mjs`. Commit the updated `mcp/dist/` files alongside source changes so `agy plugin install` continues to work without a build step for users.

## Guidelines

- Keep changes focused and minimal.
- Update all three locales (`en`, `de`, `ja`) in `mcp/src/i18n.ts` whenever you add or change UI text.
- Never add `--force`, `--no-verify`, `--tags`, or destructive operations on untracked files.
- Keep animations subtle and ensure they respect `prefers-reduced-motion`.
- Validate the plugin before opening a pull request:

```bash
agy plugin validate --strict .
```

- Check the `SessionStart` hook syntax if you touch `hooks/session-start.mjs`:

```bash
node --check hooks/session-start.mjs
```

- Add user-visible changes under `[Unreleased]` in `CHANGELOG.md`.

## Reporting bugs and proposing features

Please use the issue templates in `.github/ISSUE_TEMPLATE/`. For security issues, follow [SECURITY.md](SECURITY.md) instead of opening a public issue.
