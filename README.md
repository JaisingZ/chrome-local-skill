# chrome-local-skill

Local wrapper skill for Codex Chrome plugin bootstrap.

## Purpose

This skill keeps the `x-codex-browser-use-disable-ambient-network` workaround in a user-managed skill so it is not lost when Codex or the bundled Chrome plugin is upgraded.

It does not modify the official `browser-client.mjs`. It only sets the bootstrap flag before loading the bundled Chrome plugin runtime.

## Install

Place `chrome-local/SKILL.md` under:

```text
C:\Users\Jaising\.codex\skills\chrome-local\SKILL.md
```

Enable it in `C:\Users\Jaising\.codex\config.toml`:

```toml
[[skills.config]]
path = 'C:\Users\Jaising\.codex\skills\chrome-local\SKILL.md'
enabled = true
```

## Usage

Invoke the local skill explicitly, for example:

```text
[$chrome-local](C:\Users\Jaising\.codex\skills\chrome-local\SKILL.md) 打开 XXX
```

## Notes

- The real browser backend still comes from `chrome@openai-bundled`.
- If the bundled plugin path changes in a future release, update the absolute import path in the skill file.
