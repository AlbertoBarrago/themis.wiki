# Themis

**An open format and a reference CLI for spec-driven agentic development with a verification loop.**

Humans lay down the law: a `spec.md` with decisions and acceptance criteria, plus acceptance tests
that are locked into a contract. Agents do the work: the code, iterated until a single impartial
judge, the verifier, rules in its favour.

The point is not generating a plan; other tools do that. The point is **guaranteeing
convergence**:

- an immutable contract, locked by SHA-256 digest;
- one verifier with semantic exit codes, run by Themis itself;
- guards against shortcuts (`.only(`, `@ts-ignore`, `as any`, linter suppressions);
- a reviewer against scope creep;
- a retrospective loop that improves the agents' instructions from the evidence of each run.

> Status: early development. The format is at version `0.1`. Not published to npm yet.

## Start here

| Page | What you will find |
| --- | --- |
| [[Getting Started]] | A ten-minute walkthrough with a ready-made spec: start here |
| [[The Format]] | How a `spec.md` is written: frontmatter, decisions, acceptance criteria |
| [[How It Works]] | The full loop: plan, tests, run, review, merge, retro, and the three human gates |
| [[Verification Contract]] | The verifier, the guard, the lock and the exit codes |
| [[CLI Reference]] | Every `themis` command and option |
| [[Design Decisions]] | The architecture decision records, and why things are the way they are |
| [[Inspiration]] | Where the idea comes from |

## Links

- Website: <https://albz.it/themis/>
- Normative format: [`SPEC_FORMAT.md`](https://github.com/AlbertoBarrago/themis/blob/main/SPEC_FORMAT.md)
- Complete example: [`examples/webhook-service/spec.md`](https://github.com/AlbertoBarrago/themis/blob/main/examples/webhook-service/spec.md)
- Tried it? [Send a run report](https://github.com/AlbertoBarrago/themis/issues/new?template=run-report.yml) · Questions: [Discussions](https://github.com/AlbertoBarrago/themis/discussions)
- License: MIT
