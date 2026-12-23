# Blackbase plugins

Plugins that let AI assistants work with [Blackbase](https://blackbase.io). One folder per plugin.

| Plugin | What it does |
|---|---|
| [`blackbase`](blackbase) | Find and read your files, write and translate website drafts, and set up and check your website |

Help: https://blackbase.io/ai-apps · support@blackbase.io · Security: security@blackbase.io

The files are under the [MIT licence](LICENSE). The Blackbase name and logo are not: they stay with BLACKBASE, S.L.

## Changing a plugin

- `skills/` is shared by every assistant. Write each skill once, without naming one assistant.
- `.claude-plugin/plugin.json` and `.mcp.json` are Claude's description of the plugin. Another assistant's description goes beside them.
- Raise `version` with every release, and run `claude plugin validate ./blackbase`.
- Everything here is public: no keys, customer names or internal addresses.
