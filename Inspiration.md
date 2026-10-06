# Inspiration

Themis owes its central idea to **Boris Cherny**, the creator of Claude Code at Anthropic. In
a thread on how he uses Claude Code
([January 2, 2026](https://x.com/bcherny/status/2007179832300581177)), he wrote:

> "A final tip: probably the most important thing to get great results out of Claude Code --
> give Claude a way to verify its work. If Claude has that feedback loop, it will 2-3x the
> quality of the final result."
>
> "Verification looks different for each domain. It might be as simple as running a bash
> command, or running a test suite, or testing the app in a browser or phone simulator. Make
> sure to invest in making this rock-solid."
>
> — Boris Cherny, [13/](https://x.com/bcherny/status/2007179861115511237)

Themis takes that tip to its conclusion: if verification is what makes agents converge, make
the verifier **the only judge**, lock what it verifies so it cannot be weakened, and give it
semantic exit codes so a loop knows whether to retry or stop.

The same thread describes other practices that map onto Themis:

| In the thread | In Themis |
| --- | --- |
| "Anytime we see Claude do something incorrectly we add it to the CLAUDE.md, so Claude knows not to do it next time." (4/) | `themis retro`: the mistakes of a run become proposed changes to the agents' instructions, approved by a human. |
| "Most sessions start in Plan mode … A good plan is really important!" (6/) | `themis plan` and gate 1: no code is written before a plan is approved. |
| "I run 5 Claudes in parallel in my terminal." (1/) | `limits.parallel`: independent tasks run at once, each in its own git worktree. |
| "verify-app has detailed instructions for testing Claude Code end to end" (8/) | A separate reviewer and a verifier that the worker cannot influence. |

Quotes are verbatim from the thread; follow the links for the full context. Themis is an
independent project and is not affiliated with or endorsed by Anthropic.
