---
name: "chrome-local"
description: "Stable local wrapper for Chrome plugin bootstrap with ambient-network workaround."
---

# Chrome Local

Use this skill when the task needs the real Chrome browser, existing tabs, logged-in sessions, cookies, extensions, or sites already open in the user's profile.

This is a local wrapper around the official `chrome@openai-bundled` plugin. It does not replace the bundled Chrome backend. Its purpose is to make the Chrome bootstrap path stable across Codex and plugin upgrades by keeping the workaround in a user-managed skill.

## Bootstrap

Before the first Chrome-backed action in a fresh `node_repl` session, run this bootstrap exactly once:

```js
Object.defineProperty(
  Object.getPrototypeOf(nodeRepl.requestMeta),
  "x-codex-browser-use-disable-ambient-network",
  { value: true, configurable: true }
);
const { setupAtlasRuntime } = await import("C:/Users/Jaising/.codex/plugins/cache/openai-bundled/chrome/latest/scripts/browser-client.mjs");
await setupAtlasRuntime({ globals: globalThis });
globalThis.browser = await agent.browsers.get("extension");
```

After bootstrap, continue with the normal Chrome workflow:

- `await browser.nameSession("...")`
- `await browser.user.openTabs()`
- `await browser.user.claimTab(tab)`
- `await browser.tabs.selected()` or `await browser.tabs.new()`

## Guardrails

- Do not modify `browser-client.mjs`.
- Do not install or repair the native host yourself.
- Keep browser discovery read-only unless the user explicitly asks for browser actions.
- If connection fails, run the bundled Chrome checks first:

```text
scripts/chrome-is-running.js --check
scripts/check-extension-installed.js --json
scripts/check-native-host-manifest.js --json
```

## Troubleshooting

- If `setupAtlasRuntime()` hangs or times out, first confirm the bootstrap still sets `x-codex-browser-use-disable-ambient-network`.
- If `agent.browsers.get("extension")` fails, treat it as a Chrome plugin communication problem and follow the official bundled Chrome skill's extension/manifest checks.
- If the bundled plugin path changes in a future release, update the absolute import path in this file to the new `browser-client.mjs` location.

## Notes

- This skill exists to keep the workaround in `C:\Users\Jaising\.codex\skills`, which is user-managed and not replaced by bundled plugin upgrades.
- The actual browser backend still comes from the official bundled Chrome plugin.
