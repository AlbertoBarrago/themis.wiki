# Getting Started

This walkthrough takes a ready-made spec, a tiny slug library with three acceptance criteria,
through the whole Themis loop: plan, locked tests, a parallel run with review, and a
retrospective. Expect a few minutes of your time and some waiting while agents work.

> **Cost.** Agents run on your Claude Code account. In the run shown on the
> [website](https://albz.it/themis/), the three tasks of this spec cost about $0.52 in total;
> planning and test writing come on top. Every call's cost is logged under `.themis/runs/`.

## 1. Prerequisites

- Node.js 22 or later, and git.
- [Claude Code](https://claude.com/claude-code), logged in: `claude --version` works and an
  interactive `claude` session starts without asking you to log in.
- macOS or Linux.

## 2. Install Themis

Themis is not on npm yet. From a clone:

```sh
git clone https://github.com/AlbertoBarrago/themis.git
cd themis
npm install && npm run build && npm link   # puts `themis` on your PATH
themis --help
```

## 3. Create the project

```sh
mkdir slug-demo && cd slug-demo
git init -b main
curl -fsSLO https://raw.githubusercontent.com/AlbertoBarrago/themis/main/examples/getting-started/spec.md
```

Open [`spec.md`](https://github.com/AlbertoBarrago/themis/blob/main/examples/getting-started/spec.md)
and read it: frontmatter, three **decisions** (the public interface the tests will rely on) and
three **acceptance criteria**. AC-2 and AC-3 both depend on AC-1 only, so they will run in
parallel.

```sh
themis check
# spec.md: valid (3 acceptance criteria, 3 decisions)

themis init
```

`init` scaffolds a TypeScript project (package.json, tsconfig, Biome, vitest), installs the
dependencies and generates `.themis/`: the verifier, the guard and the agents' instructions.

## 4. Gate 1: the plan

```sh
themis plan
```

The planner proposes one task per criterion with their dependencies, and may raise
questions. **Blocking** questions mean the spec must be fixed first; **minor** ones are left to
the workers, who record their decision. Read the plan, then:

```sh
themis approve plan
```

## 5. Gate 2: the tests

```sh
themis tests
```

The test author writes `tests/acceptance/`, one `describe("AC-<n>: ...")` per criterion.
**Read them.** This is the gate that matters most: once locked, these tests define "done". You
may edit them before approving.

```sh
git add -A && git commit -m "themis contract"
themis approve tests
git add -A && git commit -m "lock contract"
```

`themis run` refuses to start on a dirty tree or with an uncommitted contract, and tells you
the exact commands when that happens.

## 6. The run

```sh
themis run
```

What to watch for:

- AC-1 starts alone; AC-2 and AC-3 start together once AC-1 is merged.
- `review asked for changes`: the reviewer caught something, often scope creep (a worker
  implementing a neighbouring criterion). It costs an iteration; this is the loop working.
- `merge conflict ...; the worker will resolve it`: two parallel tasks touched the same file.
- At the end, one line per task with iterations and cost.

Interrupt with Ctrl-C at any time and run `themis run` again to resume. Then:

```sh
themis status
```

## 7. Gate 3: the retrospective (optional)

```sh
themis retro
```

If every task passed at its first iteration there is nothing to learn and no agent is
called. Otherwise the retro agent proposes changes to the agents' instructions, each citing
the evidence from the run; review the diff, then `themis approve retro` and commit
`.themis/agents/`.

## 8. Now try your own spec

Start from a skeleton instead of a blank file:

```sh
mkdir my-project && cd my-project && git init -b main
themis new
```

```
Title [my-project]: Tic-Tac-Toe engine
One-line summary (optional): A pure game engine for two players on a 3x3 board.
Verify steps [typecheck, lint, unit, acceptance]:
Max iterations per criterion [3]:
Criteria run in parallel [2]:
Acceptance criteria, one per line; an empty title ends the list.
AC-1 title: Starts an empty game
AC-2 title: Plays alternating moves
AC-2 depends on (e.g. AC-1, AC-2; empty for none): AC-1
AC-3 title:
wrote spec.md (2 acceptance criteria)
```

An empty answer takes the default in brackets. The result passes `themis check`; replace every
`<...>` placeholder (summary, decisions, Given / When / Then) before `themis plan`, or the
planner will ask about them. Without a terminal, or with `--yes`, it writes the skeleton with
the defaults.

The quality of a run depends mostly on the spec:

- Make the **decisions** fix everything the tests touch: module paths and signatures,
  routes and payloads, environment variables. What they leave open, agents may resolve
  differently from what the tests expect.
- Keep each criterion observable: at least one `Then` stating an outcome a test can check.
- Start small: three to six criteria.

See [[The Format]] for the full rules.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| `agent unavailable` | Claude Code is not installed or not logged in. Run `claude` once interactively. |
| `the working tree has uncommitted changes` | Commit, as printed; Themis never commits your changes. |
| A task is `blocked` | The verifier exited `2`: an environment problem (a missing tool, dependencies). Fix it and run again. |
| A task is `failed` | It ran out of `limits.max_iterations`. `themis status` shows why; often the spec leaves something open. |

## Tell us how it went

Whatever the outcome, a **[run report](https://github.com/AlbertoBarrago/themis/issues/new?template=run-report.yml)**
helps more than anything else: what you built, where it got stuck, and the output of
`themis status --json`. Questions go to
[Discussions](https://github.com/AlbertoBarrago/themis/discussions).
