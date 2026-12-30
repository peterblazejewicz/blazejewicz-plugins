# blazejewicz-plugins

Plugins for AI coding agents by Piotr Błażejewicz, installable from one
marketplace called `blazejewicz`.

| Plugin | What it does for you |
|---|---|
| [cupid](https://github.com/peterblazejewicz/cupid-plugin) | Keeps an agent from writing more code than you asked for, and reviews a finished change for needless complexity |
| [good-readme](https://github.com/peterblazejewicz/good-readme-plugin) | Helps an agent write READMEs and other docs that a newcomer can use, and reviews existing ones |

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

Then add one line to your project's `AGENTS.md`. Without it, Copilot may not use
the plugin while it writes. The line is in the README of
[cupid](https://github.com/peterblazejewicz/cupid-plugin#install) and of
[good-readme](https://github.com/peterblazejewicz/good-readme-plugin#github-copilot-cli).

### Antigravity

Antigravity cannot add this marketplace. Install each plugin from its own
repository, with the command in its README.

## If you added the marketplace from cupid's repository

Before cupid 0.5.0, the `blazejewicz` marketplace was in
`peterblazejewicz/cupid-plugin`. If you added it from there, switch to this one
to get updates of cupid and the other plugins. Without the switch, cupid may
also stop loading.

In a Claude Code session, add this marketplace. It takes the place of the old
one, and your installed plugin stays:

```text
/plugin marketplace add peterblazejewicz/blazejewicz-plugins
```

Copilot refuses a second marketplace with the same name. In a terminal, remove
the old one, which also uninstalls cupid, and install again:

```text
copilot plugin marketplace remove blazejewicz --force
copilot plugin marketplace add peterblazejewicz/blazejewicz-plugins
copilot plugin install cupid@blazejewicz
```

## License

[MIT](LICENSE) for this repository. Each plugin has its own license.
