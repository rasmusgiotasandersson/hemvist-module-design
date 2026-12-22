# Hemvist module: design

An optional module for [Hemvist](https://github.com/rasmusgiotasandersson/hemvist-core) projects that make something people will see: an app, a site, a deck, a product with a name. [design.md](design.md) is the working instructions; `contrast.py` computes WCAG contrast ratios.

## Install it

**The simplest way: ask your agent.** Open the agent you already use (Claude Code, Codex and others) in your Hemvist project and say:

> Install the design module from https://github.com/rasmusgiotasandersson/hemvist-module-design

The agent looks the module over first and tells you what it contains. Nothing is installed until you say yes to that exact version. Then it installs it and adds a line to the project's `AGENTS.md` pointing to the module's instructions, so every later session knows to use them.

**By hand, in a terminal, from the project's folder:**

```bash
uv run .hemvist/scripts/module.py add design https://github.com/rasmusgiotasandersson/hemvist-module-design
```

This reviews the module and installs nothing. It prints what the module declares and contains, and the commit it looked at. To install exactly that commit, run the same command again with `--apply <commit>`:

```bash
uv run .hemvist/scripts/module.py add design https://github.com/rasmusgiotasandersson/hemvist-module-design --apply <commit>
```

**What ends up in the project.** The module lands in `modules/design/`, its pin (the commit it was taken at) is recorded in `modules.toml`, and both are committed as the project's own change, never as a change to `.hemvist/`. Later, `module.py update design` reviews what changed since the pin the same way; nothing updates on its own.

Declared capabilities: `instructions` (the markdown) and `scripts` (`contrast.py`, standard library only). MIT licence.
