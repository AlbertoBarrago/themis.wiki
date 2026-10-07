# CLI Reference

Requirements: Node.js 22+, git, and [Claude Code](https://claude.com/claude-code) logged in
(the only agent adapter so far). Themis never calls an LLM API itself; it drives the agent CLI.

Not on npm yet (the package will be `themis-spec`, the command `themis`). From a clone:

```sh
npm install && npm run build && npm link
```

## Commands

| Command | What it does |
| --- | --- |
| `themis new [spec] [--yes] [--force]` | Writes a spec skeleton (default `spec.md`) that passes `themis check`, with `<...>` placeholders to fill in. In a terminal a short wizard asks for the title, the verify steps, the limits and the criteria with their dependencies; without one, or with `--yes`, it uses the defaults. Refuses to overwrite unless `--force`. |
| `themis check [spec] [--json]` | Validates a spec; every diagnostic has a line, a column, a stable code and, for frontmatter, the field path. |
| `themis init [--spec <path>] [--executor local\|lima] [--force] [--skip-install]` | Scaffolds an empty folder (or checks an existing project) and generates `.themis/` and the agent protections. |
| `themis plan [--spec <path>] [--force]` | Planner agent, no tools, structured output, validated against the spec. |
| `themis approve plan [--force]` | Gate 1. Refuses if the spec changed, or if there are blocking questions (unless `--force`). |
| `themis tests [--force]` | Test-author agent, read-only tools. Themis writes the files after checking paths, coverage and forbidden markers. |
| `themis approve tests [--force]` | Gate 2. Re-checks the files on disk and locks the contract in `.themis/lock.json`. |
| `themis run [task] [--executor local\|lima]` | Runs the whole graph, or one task. Resumable. |
| `themis status [--json]` | Read-only report: gates, and per task its status, iterations, cost and what went wrong. |
| `themis retro` | Retro agent proposes changes to the agents' instructions, citing the run's evidence. |
| `themis approve retro` | Gate 3. Applies the proposal, unless an instruction file changed since. |

Common options: `--spec <path>` (default `spec.md`), `--agent <name>` (default `claude-code`),
`-h, --help`.

## A full session

```sh
mkdir greeter && cd greeter && git init -b main
themis new                          # wizard: title, verify steps, limits, criteria
$EDITOR spec.md                     # replace the <...> placeholders

themis check
themis init

themis plan
themis approve plan                 # gate 1

themis tests                        # read the tests; you may edit them
git add -A && git commit -m "themis contract"
themis approve tests                # gate 2: the contract is locked
git add -A && git commit -m "lock contract"

themis run
themis status

themis retro
themis approve retro                # gate 3
git add .themis/agents && git commit -m "chore: apply themis retro"
```

## What Themis generates

```
.themis/
  verify.sh          the verifier
  guard.mjs          locked-file digests and forbidden-marker scan
  agents/            planner, test-author, worker, reviewer, retro instructions
  tasks.json         the plan (draft or approved)
  tests.json         the acceptance-test gate
  lock.json          sha256 of every file in the contract
  state.json         run state, per task and iteration (git-ignored)
  runs/              every agent call, and the pending retro proposal (git-ignored)
  worktrees/         one checkout per running task (git-ignored)
.claude/settings.json  deny rules on the contract, for interactive sessions
```

Next: [[Design Decisions]].
