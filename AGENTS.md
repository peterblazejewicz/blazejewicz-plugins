# AGENTS.md

How agents work in this repository. Claude Code loads it through
`.claude/CLAUDE.md`.

## The project

The marketplace `blazejewicz`: two lists of plugins, and nothing else. The
plugins are in their own repositories.

| Path | Purpose |
|---|---|
| `.claude-plugin/marketplace.json` | The list for Claude Code |
| `.github/plugin/marketplace.json` | The list for GitHub Copilot CLI. Each source has `"path": "copilot"`, the folder of the Copilot plugin |
| `README.md` | For people who want to install a plugin |

## Rules

- **Never rename the marketplace.** Every install id ends in `@blazejewicz`.
- **Change both lists together,** and the table in `README.md` with them. The
  descriptions are the ones in each plugin's `plugin.json`.
- **No versions here.** Each plugin sets its version in its own manifests, so a
  release needs no change in this repository.
- **List a plugin only after its repository is public** and its default branch
  holds the plugin.
- **Before you remove or rename a plugin,** read "Rename or remove a plugin" in
  the [Claude Code docs](https://code.claude.com/docs/en/plugins/host-marketplace).
- **Validate:** `claude plugin validate . --strict`. It checks only the list for
  Claude Code.
- **Test installs in a throwaway configuration,** not in the user's own: set
  `CLAUDE_CONFIG_DIR` for `claude`, or `COPILOT_HOME` and `COPILOT_CACHE_HOME`
  for `copilot`, to an empty folder outside the repository.

## Git

- Do not commit unless the user asks.
- Never push, force-update a branch or rewrite history without an explicit
  request.
