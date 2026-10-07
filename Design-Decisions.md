# Design Decisions

Choices not covered by the format are recorded as short architecture decision records in
[`docs/decisions/`](https://github.com/AlbertoBarrago/themis/tree/main/docs/decisions). Every
runtime dependency has one.

| ADR | Decision |
| --- | --- |
| [0001](https://github.com/AlbertoBarrago/themis/blob/main/docs/decisions/0001-runtime-and-module-format.md) | Runtime: Node.js 22+, TypeScript, ESM |
| [0002](https://github.com/AlbertoBarrago/themis/blob/main/docs/decisions/0002-cli-argument-parsing.md) | CLI argument parsing with `node:util` `parseArgs` |
| [0003](https://github.com/AlbertoBarrago/themis/blob/main/docs/decisions/0003-yaml-parser.md) | YAML parser: `yaml` |
| [0004](https://github.com/AlbertoBarrago/themis/blob/main/docs/decisions/0004-schema-validation.md) | Schema validation: `zod` |
| [0005](https://github.com/AlbertoBarrago/themis/blob/main/docs/decisions/0005-dev-toolchain.md) | Development toolchain: Biome, TypeScript, vitest |
| [0006](https://github.com/AlbertoBarrago/themis/blob/main/docs/decisions/0006-executor-and-agent-interfaces.md) | Executor and agent adapter interfaces |
| [0007](https://github.com/AlbertoBarrago/themis/blob/main/docs/decisions/0007-verifier-and-lock.md) | Generated verifier, guard and lock file |
| [0008](https://github.com/AlbertoBarrago/themis/blob/main/docs/decisions/0008-node-ts-project-scaffold.md) | `node-ts` project scaffold and detection |
| [0009](https://github.com/AlbertoBarrago/themis/blob/main/docs/decisions/0009-claude-code-adapter.md) | Claude Code adapter: the `claude -p` contract |
| [0010](https://github.com/AlbertoBarrago/themis/blob/main/docs/decisions/0010-plan-and-tasks-file.md) | `themis plan`, `approve plan` and `.themis/tasks.json` |
| [0011](https://github.com/AlbertoBarrago/themis/blob/main/docs/decisions/0011-acceptance-tests-and-lock.md) | `themis tests`, `approve tests` and the lock |
| [0013](https://github.com/AlbertoBarrago/themis/blob/main/docs/decisions/0013-run-in-lima-vm.md) | `themis run` and execution in a dedicated Lima VM |
| [0014](https://github.com/AlbertoBarrago/themis/blob/main/docs/decisions/0014-worktrees-review-parallelism.md) | Worktrees, reviewer, parallelism and resume |
| [0015](https://github.com/AlbertoBarrago/themis/blob/main/docs/decisions/0015-status-and-retro.md) | `themis status`, `retro` and `approve retro` |
| [0016](https://github.com/AlbertoBarrago/themis/blob/main/docs/decisions/0016-spec-wizard.md) | `themis new`: a spec skeleton with a terminal wizard |

## Principles behind them

- **The CLI never calls LLM APIs directly.** Agents run through an `AgentRunner` interface;
  only a Claude Code adapter exists today, and no other module depends on Claude Code.
- **Agent output is never trusted.** Plans, tests, review verdicts and retro proposals are
  parsed and validated mechanically; invalid answers go back to the agent with the reasons.
- **Every process goes through an `Executor`**, so the same orchestration runs on the host or
  in a VM, and tests run with fakes.
- **Few dependencies.** `yaml` and `zod` at runtime; everything else is Node's standard
  library and git.
