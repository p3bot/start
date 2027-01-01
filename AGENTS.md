# start

Go CLI that composes a prompt from CUE-defined agents, roles, contexts and tasks, then launches an AI coding agent with it. It is a launcher, not an agent harness: after launch the agent replaces the process.

Module `github.com/p3bot/start`. Modules come from the CUE Central Registry and are written in a separate repository, [p3bot/library](https://github.com/p3bot/library).

## Layout

- `cmd/start/`: entry point
- `internal/cli/`: Cobra commands, and the module resolution engine (`engine.go`, `resolve.go`)
- `internal/cli/help/`: embedded `start help` topics, including the JSON and exit-code contract
- `internal/orchestration/`: prompt composition, agent execution and first-run auto-setup
- `internal/modules/`: candidate gathering, install, and edits to user CUE files
- `internal/cue/`, `internal/config/`, `internal/registry/`, `internal/cache/`: config loading, paths, registry client, index cache
- `internal/skills/`: agent skills and the agentdex catalog
- `test/`: integration and e2e tests, with fixtures

## Commands

```bash
go build -o start ./cmd/start
scripts/invoke-linter            # golangci-lint; add `-- --fix` to fix
scripts/invoke-tests             # lint, then unit tests
scripts/invoke-tests -a          # adds integration and e2e, builds bin/start, needs network
go test ./internal/cli/... -run TestName
```

Run `scripts/invoke-tests -i` before declaring work complete.

Warning: the built binary uses the real config in `~/.config/start`. Even with `--dry-run`, launch commands, `start get` and `start describe` install a missing registry module there, and a first run writes a new config. To try a build, point `HOME`, `XDG_CONFIG_HOME` and `XDG_CACHE_HOME` at a temporary directory, and use `--dry-run` so no agent starts.

## Rules

Resolution:

- Every surface that selects one module uses the shared engine in `internal/cli/engine.go` over `modules.GatherCandidates`. Do not add a second matcher.
- Resolution matches names only, literally and ignoring case. Regex, description and tag matching belong to `start search` and `start install`.
- A name missing from an unreachable registry is a transient error, not a not-found error.
- Index liveness is decided once per invocation. Do not add another cache check.

Configuration:

- Config order is a contract, because prompts are composed in that order. Never pass entries through Go map iteration.
- A local agent, role, context or task replaces the global one of the same name whole. Fields are not merged.
- Edit user CUE files only through the AST functions in `internal/modules`, so comments, order and unknown fields survive.

Output and errors:

- For `start get` and `--json`, stdout carries only the result. Menus, progress and notices go to stderr.
- Tag errors with a sentinel from `internal/fault`. The exit-code mapper reads error types, never message text.
- A changed `--json` shape or exit code is a breaking change.
- Take colours from `internal/tui`. Do not define them elsewhere.

Launch:

- Process replacement (`syscall.Exec`) is the last act of a launch. Deferred cleanup and later writes never run.
- Linux and macOS only. The code does not build for Windows.

Tests:

- Use real CUE validation and real files in `t.TempDir()`, not mocks.
- Unit and integration tests stay offline. The e2e tests use the live registry, so a library publish can break them. New registry-backed commands get their client from `getProvider(cmd)()`, not `registry.NewClient()`, so tests can stub it.
- Tests that call `os.Chdir` or change `color.NoColor` must not use `t.Parallel()`.

## Library modules

- Modules, their schemas and the index are not in this repository. Change them in p3bot/library and publish them; `start` fetches the latest version of `index@v1` and `schemas@v1` at runtime, so there is no dependency here to bump.
- Publish a schema change before the `start` code that relies on it. `start doctor` checks user config against the published schemas.
- Keep the `category:name` address form. Published modules, and the `start get` calls in their prompts, depend on it.

## Changes that go together

- Command, flag or behaviour: update its `--help` text and any topic in `internal/cli/help/` that describes it.
- Resolution, role selection or index caching: update `docs/module-resolution.md`.
- `--json` shape or exit code: update `internal/cli/help/schemas.md` and the drift tests in `schemas_drift_test.go` or `json_capture_test.go`.
- Module field: update `CategoryFieldOrder` and `CategoryHasField` in `internal/modules/configfile.go`, the struct and decoder in `config_types.go`, the builder in `config_writers.go`, and the display in `metadata_writers.go`. A field missing from the first list is dropped on install.
- `cliVersion`, `commit` or `buildDate` in `internal/cli/root.go`: the formula in p3bot/homebrew-tap sets them with `-ldflags -X`, which ignores a wrong name without an error.

## Commits

Scoped Commits (https://scopedcommits.com): `<scope>: <description>`, for example `cli, modules: add min_members to tasks`. The scope is the subsystem or area touched; separate several with commas. Do not use `feat` or `fix` type prefixes.

## Further reading

- `docs/module-resolution.md`: before changing how names, `--model`, default roles or `uses` resolve, or when the index is fetched.
- `docs/config-merge-semantics.md`: before changing how config is loaded, merged or written.
- `docs/utd-pattern.md`: before changing `file`, `command`, `prompt`, placeholders or `@module/` paths.
- `docs/testing-strategy.md`: before adding a test that touches the registry, config or a build tag.
- `docs/colour-standard.md`: before adding coloured output.
- `docs/vision.md`: for scope and non-goals when considering a feature.
