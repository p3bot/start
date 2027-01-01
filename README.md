<p align="center">
  <img src="images/start.png" alt="start" width="320">
</p>

[![License: MPL 2.0](https://img.shields.io/badge/License-MPL_2.0-brightgreen.svg)](https://opensource.org/licenses/MPL-2.0)
[![Go Report Card](https://goreportcard.com/badge/github.com/p3bot/start)](https://goreportcard.com/report/github.com/p3bot/start)
[![Go Reference](https://pkg.go.dev/badge/github.com/p3bot/start.svg)](https://pkg.go.dev/github.com/p3bot/start)
[![GitHub Tag](https://img.shields.io/github/v/tag/p3bot/start)](https://github.com/p3bot/start/tags)

# start

Stop re-explaining yourself to every AI session.

Each new session with a coding agent begins the same way: what the project is, how the agent should behave, what you want done. `start` puts that together for you. It builds a prompt from your role, your project's context and the task at hand, then launches the AI command-line tool you already use.

```bash
# Open a session that already knows the project
start

# Bring in a Go expert
start --role golang/assistant

# Run a reusable task, with your own instructions added
start task review/pre-commit "focus on error handling"
```

It is for developers who start AI sessions every day, and for teams who want to share prompts that work. `start` is a launcher, not an agent: once the session opens, your agent takes over.

## Why start

- **Keep your agent.** The library has ready-made setups for Claude Code, Gemini, GitHub Copilot, Grok, Antigravity and aichat. Any other command-line agent needs only a command template.
- **Roles you can reuse.** Define an expert once and use it in every project. Many library roles come in three modes: `agent` works alone, `assistant` works with you and `teacher` explains as it goes.
- **Tasks instead of retyping.** Code review, GitHub issue triage, design discussion and Go debugging are a command each, and you can write your own.
- **Context that loads itself.** Files such as `AGENTS.md`, command output and details of your environment go into the prompt without being asked for.
- **A library to draw on.** Name a role, context, task or agent you do not have and `start` installs it from the [p3bot library](https://github.com/p3bot/library). It can also install skills for the agents it finds on your machine.
- **Personal or per project.** Keep your own setup in `~/.config/start/`, and commit a project's setup to the repository in `.start/`.
- **Config that is checked.** Configuration is written in [CUE](https://cuelang.org). Conflicting values stop the run with an error, and `start doctor` checks your files against the published schemas.

## Install

`start` runs on Linux and macOS. You need at least one AI command-line tool installed, and network access for the first run.

Homebrew:

```bash
brew tap p3bot/tap
brew trust p3bot/tap
brew install p3bot/tap/start
```

With Go 1.25.8 or later:

```bash
go install github.com/p3bot/start/cmd/start@latest
```

## Get started

Run `start` in a project. The first run finds your installed agent, writes a config for it and sets up `AGENTS.md` as project context.

```bash
# See the role, context and prompt without launching the agent
start --dry-run

# Find something useful in the library, then look inside it
start search golang
start describe golang/teacher

# Ask one question with minimal context
start prompt "Explain this error: 404 Not Found"

# Save a command you use often, then run it
start alias set pc task review/pre-commit
start pc
```

Run `start --help` for every command, and `start doctor` if something looks wrong.

## More

- [Writing prompts from files, commands and templates](docs/utd-pattern.md)
- [How global and project config combine](docs/config-merge-semantics.md)
- [How names are matched](docs/module-resolution.md)
- [Vision and non-goals](docs/vision.md)
- [Report an issue](https://github.com/p3bot/start/issues). Pull requests are welcome against `main`.

## Licence

[Mozilla Public License 2.0](LICENSE).

Written by Grant Carthew <grant@carthew.net>.
