# blazejewicz-plugins

Plugins for AI coding agents by Piotr Błażejewicz, installable from one
marketplace called `blazejewicz`.

| Plugin | What it does for you |
|---|---|
| [cupid](https://github.com/peterblazejewicz/cupid-plugin) | Keeps an agent from writing more code than you asked for, and reviews a finished change for needless complexity |
| [good-readme](https://github.com/peterblazejewicz/good-readme-plugin) | Helps an agent write READMEs and other docs that a newcomer can use, and reviews existing ones |
| [good-commit](https://github.com/peterblazejewicz/good-commit-plugin) | Keeps the commit messages an agent writes short and clear, and reviews the ones you have not pushed yet |
| [good-adr](https://github.com/peterblazejewicz/good-adr-plugin) | Keeps the architecture decision records an agent writes short and readable, and reviews existing ones |

This repository holds only the lists. Each plugin has its own repository, with
its documentation, its code and its issues.

## Install

The commands install cupid. For another plugin, use its name from the table.

Already have a `blazejewicz` marketplace from cupid's repository? Use
[the steps below](#if-you-added-the-marketplace-from-cupids-repository) instead.

### Claude Code

In a session:

```text
/plugin marketplace add peterblazejewicz/blazejewicz-plugins
/plugin install cupid@blazejewicz
```

### GitHub Copilot CLI

In a terminal:

```text
copilot plugin marketplace add peterblazejewicz/blazejewicz-plugins
copilot plugin install cupid@blazejewicz
```

Then add the plugin's own line to your project's `AGENTS.md`. Without it, Copilot
may not use the plugin while it writes. Copy the line from the README of each
plugin you install:
[cupid](https://github.com/peterblazejewicz/cupid-plugin#install),
[good-readme](https://github.com/peterblazejewicz/good-readme-plugin#github-copilot-cli),
[good-commit](https://github.com/peterblazejewicz/good-commit-plugin#github-copilot-cli),
[good-adr](https://github.com/peterblazejewicz/good-adr-plugin#github-copilot-cli).

### Antigravity

Antigravity cannot add this marketplace. Install each plugin from its own
repository, with the command in its README.

## If you added the marketplace from cupid's repository

The `blazejewicz` marketplace used to be in `peterblazejewicz/cupid-plugin`. If
you added it from there, switch to this one to get updates of cupid and the
other plugins. Without the switch you get no more updates, and Claude Code
reports that the `marketplace.json` file is no longer present.

### Switch in Claude Code

Claude Code refuses a second marketplace with the same name. Remove the old one,
which also uninstalls cupid, and install again.

Run the commands in a terminal, in a folder that is not one of your projects. If
a project's `.claude/settings.json` names this marketplace or cupid, `remove` also
deletes those entries from that file:

```text
claude plugin marketplace remove blazejewicz
claude plugin marketplace add peterblazejewicz/blazejewicz-plugins
claude plugin install cupid@blazejewicz
```

If your project's `.claude/settings.json` names `peterblazejewicz/cupid-plugin`
under `extraKnownMarketplaces`, change it there to
`peterblazejewicz/blazejewicz-plugins`.

### Switch in GitHub Copilot CLI

Copilot refuses a second marketplace with the same name. In a terminal, remove
the old one, which also uninstalls cupid, and install again:

```text
copilot plugin marketplace remove blazejewicz --force
copilot plugin marketplace add peterblazejewicz/blazejewicz-plugins
copilot plugin install cupid@blazejewicz
```

## License

[MIT](LICENSE) for this repository. Each plugin has its own license.
