# chrome-local-skill

`chrome-local` connects Codex to the user's existing Chrome session through the official Desktop Chrome plugin. It follows the installed plugin's current instructions rather than maintaining a separate bootstrap implementation.

## Installation

Copy the `chrome-local` directory into `$CODEX_HOME/skills` (normally `~/.codex/skills`). The installed entrypoint should be `$CODEX_HOME/skills/chrome-local/SKILL.md`.

The current skill targets the Windows installation at `C:/Users/Jaising/.codex`. Review that path for a different local installation.

Install and enable the official Chrome integration through **Settings → Computer use**. A compatible Browser runtime must also be available; the Chrome extension alone does not prove that the Desktop runtime can load.

## Usage

Ask Codex to use `chrome-local` to inspect an existing Chrome tab. For article inspection, open the target page in Chrome first and provide its exact URL.

The skill reads the installed `chrome/latest/skills/control-chrome/SKILL.md`, loads the supported runtime, reads its complete interface documentation, and checks connectivity by enumerating real user tabs. It claims only the selected tab.

For read-only tasks, it preserves the tab, login state, and page position. It does not navigate, reload, scroll, close tabs, or create replacement tabs.

## Diagnostics

The skill distinguishes runtime loading failures, extension communication failures, missing target tabs, tabs owned by another session, page access restrictions, and incomplete content.

A missing `browser-service.mjs` is a Desktop runtime problem, not evidence that the website login failed. Follow the installed plugin's supported recovery instructions. If recovery was already attempted, report the failed stage without repeatedly recommending the same steps.

## Boundaries

- No legacy `setupAtlasRuntime`, global-agent bootstrap, or ambient-network workaround.
- No manual changes to bundled runtime files, extension files, or native hosts.
- No credential inspection or export.
- No substitute browser, anonymous requests, or raw CDP workaround for failed read-only access.
- Releasing temporary control follows the current plugin documentation and leaves the user's original tabs open.

See [chrome-local/SKILL.md](chrome-local/SKILL.md) for the authoritative workflow.
