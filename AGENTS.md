# AGENTS.md

How agents work in this repository. Claude Code loads it through
`.claude/CLAUDE.md`.

## The project

The marketplace `blazejewicz`: two lists of plugins, and nothing else. The
plugins are in their own repositories.

| Path | Purpose |
|---|---|
| `.claude-plugin/marketplace.json` | The list for Claude Code |
| `.github/plugin/marketplace.json` | The list for GitHub Copilot CLI. Each source has `"path": "copilot"`, the folder of the Copilot plugin; good-adr has none, because its root is the plugin for all tools |
| `README.md` | For people who want to install a plugin |

## Rules

- **Never rename the marketplace.** Every install id ends in `@blazejewicz`.
- **Change both lists together,** and the table in `README.md` with them. The
  descriptions are the ones in each plugin's `plugin.json`.
- **Every source names a release tag** in `ref`, so that users get releases and
  never unfinished work from a plugin's `main`. Do not add `version`: the
  plugin's own manifests hold it.
- **The list for Claude Code uses `url` sources with an `https://` address,** not
  `github` ones. For a `github` source, `/plugin install` in a session fails for
  users who have no GitHub SSH key
  ([docs](https://code.claude.com/docs/en/plugins/host-marketplace)).
- **A tag must be pushed before it is listed.** Otherwise installs fail. Check
  with `git ls-remote --tags https://github.com/peterblazejewicz/<repository>`.
- **Before you remove or rename a plugin,** read "Rename or remove a plugin" in
  the [Claude Code docs](https://code.claude.com/docs/en/plugins/host-marketplace).
- **Validate:** `claude plugin validate . --strict`. It checks only the list for
  Claude Code.
- **Test installs in a throwaway configuration,** not in the user's own: set
  `CLAUDE_CONFIG_DIR` for `claude`, or `COPILOT_HOME` and `COPILOT_CACHE_HOME`
  for `copilot`, to an empty folder outside the repository.

## Releasing a plugin

1. The plugin's repository comes first: version raised, merged to `main`, tag
   `v<version>` pushed. Its `AGENTS.md` has the steps.
2. Set `ref` to the new tag in both lists.
3. Validate, and test the install in a throwaway configuration of each tool.
4. After the push, users get the release the next time they update.

A forgotten step 2 breaks nothing: users stay on the previous release.

## Git

- Do not commit unless the user asks.
- Never push, force-update a branch or rewrite history without an explicit
  request.
