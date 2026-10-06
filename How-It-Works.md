# How It Works

```
 you write spec.md        decisions + acceptance criteria
        │
 themis init              generates the judge: verifier + guard (no AI involved)
        │
 themis plan              planner agent → task graph, checked against the spec
        │                 + questions about ambiguities in the spec
 themis approve plan      GATE 1: does the plan make sense?
        │
 themis tests             test-author agent → acceptance tests, checked for coverage
 themis approve tests     GATE 2: is this what I want? → tests locked by digest
        │
 themis run               per task, in its own git worktree, no human involved:
                          worker edits → Themis verifies → reviewer reads the diff
                          → merge → full verification of the branch
        │
 themis retro             retro agent → changes to the agents' instructions
 themis approve retro     GATE 3: apply them
```

**Three human gates, and only three.** You decide *what* (the spec) and *when it is done* (the
locked tests); agents decide *how* (the code); the verifier decides *whether they did it*.

## 1. Plan (gate 1)

A planner agent, with no tools, returns a task graph as structured output. Themis never trusts
it as is; it checks mechanically that:

- there is exactly one task per criterion, plus at most one `setup` task;
- every dependency declared with `Depends:` is kept;
- every added dependency is justified with a reason;
- the graph has no cycles.

Rejected answers go back to the planner with the reasons, up to three attempts. The planner
also raises **questions** about the spec: `blocking` (criteria that contradict each other or
cannot be verified: fix the spec) or `minor` (details a worker may decide and record).
`themis approve plan` refuses blocking questions unless forced.

## 2. Tests (gate 2)

A test-author agent with read-only tools writes the acceptance tests. Themis checks paths,
coverage (one group per criterion) and forbidden markers before writing them. You read them
and may edit them. `themis approve tests` re-validates the files on disk and records the
SHA-256 of the tests, the spec, the verifier and the tool configuration in
`.themis/lock.json`.

**This gate matters most**: once the tests are locked, "done" means `.themis/verify.sh` exits
`0`, and nobody needs to ask you again.

## 3. Run

Each task works in its own git worktree (`.themis/worktrees/<task>`, branch `themis/<task>`),
up to `limits.parallel` at once, as soon as its dependencies are done. Every iteration:

1. syncs the worktree with the working branch, so code merged meanwhile is present (a
   conflict is handed to the worker to resolve);
2. the **worker** agent edits the code;
3. **Themis runs the verifier itself** on the task's criterion plus the criteria already merged.
   Exit `1` feeds `.verify.log` into the next iteration; exit `2` blocks the task;
4. a **reviewer** agent (read-only) reads the committed diff and approves, or asks for changes:
   scope creep, faked behaviour, broken decisions. Changes cost an iteration;
5. Themis **merges** into the working branch and runs the full verifier there. If the
   combination fails, Themis undoes its own merge and the task goes on.

A task fails when it runs out of `limits.max_iterations`. State is written atomically after
every step (`.themis/state.json`): interrupt with Ctrl-C and run again to resume. Minor
decisions taken by a worker are passed to later workers as settled, so the same question is
never answered twice in different ways.

Themis never commits your changes, never force-pushes, and only ever undoes a merge it has
just made. The working tree must be clean and the contract committed before `run`.

`themis status` shows the gates and every task at any time: status, iterations against the
budget, cost, and what went wrong.

## 4. Retrospective (gate 3)

`themis retro` turns the mistakes of a run into better instructions for the next one.

1. Themis extracts the **evidence** deterministically, each item with a stable id:
   `AC-1#1:verify` (verifier failure), `AC-2#1:review` (reviewer objection),
   `AC-2#2:conflict`, `AC-2#3:reverted`, `AC-1#2:denied` (tool calls refused by the
   protections), `AC-2:failed`, `AC-1:choice-1` (a worker's decision).
2. The retro agent looks for recurring patterns and proposes text replacements in the
   planner, test-author, worker or reviewer instructions, each citing the evidence ids.
3. Themis rejects proposals that target any other file (including the retro agent's own
   instructions, the tests, the verifier or the spec), cite unknown evidence, or whose text
   does not match exactly once.
4. The proposal is printed as a diff. Nothing changes until **`themis approve retro`**, which
   refuses if an instruction file changed in the meantime.

## Running agents in a VM

Workers edit files and run arbitrary shell commands. `--executor lima` runs them, together
with git, npm and the verifier, in a dedicated [Lima](https://lima-vm.io) VM that sees nothing
of your machine except `~/themis-workspaces`.

Next: [[Verification Contract]].
