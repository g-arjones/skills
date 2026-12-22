# Autoproj Skills

[Agent Skills](https://agentskills.io) that teach coding agents to work in
[autoproj](https://github.com/rock-core/autoproj) workspaces: how to find a
package's real paths, run commands in the right directory and environment, build,
test, and diagnose failures.

The skills use only what the Agent Skills specification defines, so the same files
work in Claude Code, GitHub Copilot, Codex, and other agents that support it.

## Skills

| Skill | What it does |
|-------|--------------|
| `autoproj` | Rules, commands, and reference for working in an autoproj workspace. The other skills build on it. |
| `autoproj-build-test` | Builds and tests one package and reports the real output. |
| `autoproj-run-checks` | Runs a package's tests and the linters and type-checkers it configures. |
| `autoproj-triage-build` | Finds the root cause of a failing build or test, and fixes it or proposes a fix. |
| `autoproj-new-package` | Scaffolds a CMake or Python package and registers it in the workspace. |

## Installation

This repository is both a plugin and the marketplace that lists it. To install from a
local clone, use its path instead of `g-arjones/skills`.

### Claude Code

```bash
claude plugin marketplace add g-arjones/skills
claude plugin install autoproj@autoproj-skills
```

### GitHub Copilot CLI

```bash
copilot plugin marketplace add g-arjones/skills
copilot plugin install autoproj@autoproj-skills
```

### Codex

```bash
codex plugin marketplace add g-arjones/skills
codex plugin add autoproj@autoproj-skills
```

### VS Code

Add the marketplace to your settings, then install the `autoproj` plugin from it:

```json
"chat.plugins.marketplaces": ["g-arjones/skills"]
```

### Other agents

Copy or symlink all the folders in `skills/` into the directory where your agent looks
for skills, such as `.agents/skills/`. Install them together, because they refer to
each other.

## Usage

Agents load the skills on their own when a request matches, for example:

- "Build `drivers/imu` and run its tests."
- "Why does `amake` fail on this package?"

You can also call a skill by name and add the package. In Claude Code:

```text
/autoproj:autoproj-build-test drivers/imu
```

If you leave the package out, the build and check skills use the one that owns the
current directory.

If a package's tests are disabled in autoproj, the agent asks before enabling them,
because that changes the workspace configuration until you run
`autoproj test disable <package>`.

## Development

Check the plugin and try it from your clone:

```bash
claude plugin validate .
claude --plugin-dir .
```

To release a change, increase `version` in `.claude-plugin/plugin.json`. Otherwise,
people who already installed the plugin don't get the update.

## License

[MIT](LICENSE)
