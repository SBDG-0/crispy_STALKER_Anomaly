# Debug Map Auto Load development notes

## 2026-11-28 — packaging repair (1.0.0.0)

- Existing script was present with blank package metadata and no README, blocking repository-wide builds.
- No established project version was found; assigned 1.0.0.0 under the parent AGENTS.md fallback rule.
- Added required metadata and user documentation based on modxml_crispy_auto_debug_map.script; runtime code was not changed or tested in-game.
