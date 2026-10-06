# The Format

A Themis spec is a UTF-8 Markdown file, conventionally `spec.md` at the repository root. The
normative definition is [`SPEC_FORMAT.md`](https://github.com/AlbertoBarrago/themis/blob/main/SPEC_FORMAT.md);
this page is a guided tour. The format is meant to be useful **without the CLI**: a team can
write specs, lock acceptance tests and run a verifier by hand.

## The law and the work

- **The law, owned by humans.** The spec (decisions and acceptance criteria) and the locked
  acceptance tests that translate it into an executable contract. Agents read it and never
  change it.
- **The work, produced by agents.** The implementation, iterated until the verifier passes.

## A minimal spec

```markdown
---
themis: 0.1
stack: node-ts
verify: [typecheck, lint, unit, acceptance]
limits: { max_iterations: 5, parallel: 3 }
models: { planner: strong, worker: fast, reviewer: strong }
---

# Greeting service

## Decisions
- `src/greet.ts` exports `greet(name: string): string`.

## AC-1 Greets by name
Depends: none
- Given the name "Ada"
- When greet is called
- Then it returns "Hello, Ada"
```

## Frontmatter

| Field | Required | Meaning |
| --- | --- | --- |
| `themis` | yes | Format version, `0.1`. Compared as source text, so `0.10` is not `0.1`. |
| `stack` | yes | How the verifier runs each step. Version 0.1 defines `node-ts` (Node.js 22+, TypeScript, ESM, vitest). |
| `verify` | yes | Enabled steps among `typecheck`, `lint`, `unit`, `infra`, `migrate`, `acceptance` (mandatory). The `guard` always runs. |
| `limits` | no | `max_iterations` (1–50, default 5) per criterion, `parallel` (1–16, default 3) tasks at once. |
| `models` | no | Abstract tiers `strong` / `fast` per role: `planner`, `worker`, `reviewer`, `retro`. The agent adapter maps them to concrete models. |

Keys starting with `x-` are extensions and are ignored; any other unknown key is an error, so
typos are caught early.

## Body

Only ATX headings `#` and `##` carry structure (never inside fenced code blocks).

- **`# Title`**: exactly one, naming the service or feature.
- **`## Decisions`**: design choices made by a human. Agents must respect them and never
  reopen them. Each top-level list item is one decision.
- **`## AC-<n> <title>`**: one acceptance criterion. It is a node of the task graph, the unit of
  work for the agents, and a group of acceptance tests.
- **Any other `##` section**: free context for humans and agents.

### Write decisions for the tests

Acceptance tests are written and locked **before any code exists**. The decisions should
therefore fix the public interface those tests rely on: module paths and exported signatures,
HTTP routes and payloads, environment variables, ports, infrastructure and migrations.
Anything the tests touch and the decisions leave open is an ambiguity the implementation may
legitimately resolve differently.

### Acceptance criteria

- **`Depends:`** (optional, before the first clause): `Depends: none`, or
  `Depends: AC-1, AC-3`. Without the line, the planner may infer dependencies, which you
  approve at gate 1. A planner may add dependencies, never remove declared ones. The graph
  must be acyclic.
- **Clauses** (required): list items, preferably Given / When / Then, with at least one
  `Then` stating an observable outcome.

## Binding to tests

Each criterion `AC-<n>` has a group of acceptance tests whose names start with `AC-<n>:`. The
colon is mandatory, so `AC-1` never matches `AC-10`. For `node-ts`, tests live under
`tests/acceptance/`, one top-level `describe("AC-<n>: <title>", ...)` per criterion.

## Diagnostics

`themis check` reports every problem at once, each with a line, a column, a stable code and,
for the frontmatter, the field path. The code table is in section 7 of `SPEC_FORMAT.md`.

Next: [[How It Works]].
