# Security Policy

## Supported Versions

Only the latest release receives security fixes. Please update to the newest version before reporting, and mention the version or commit you tested.

## Reporting a Vulnerability

Please **do not** open a public issue for security vulnerabilities.

Instead, use [GitHub's private vulnerability reporting](https://github.com/visualfusion/project-pulse/security/advisories/new) for this repository, or reach out to the maintainer directly.

Include:

- A description of the vulnerability and its potential impact
- Steps to reproduce (a minimal example helps)
- The affected version or commit

You should get an initial response within a few days. Once a fix is available, we will coordinate disclosure and credit you in the fix unless you prefer otherwise.

## Scope

Project Pulse runs locally as an MCP server over stdio. Areas of particular interest:

- Repository and path validation in `mcp/src/server.mjs` (`resolveRepo`, `isSafeRelativePath`)
- Argument validation for commit hashes, branch names, and stash refs (`isValidCommitHash`, `isValidBranchName`, `isValidStashRef`)
- Safety guards around `push_repo`, `pull_repo`, and `discard_file`
- HTML escaping and CSP isolation in `mcp/src/app.ts` and `mcp/build.mjs`
