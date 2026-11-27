# Demand mutation-verified coverage

One evidence form added to the review→refine loop: a dedicated **prover** mutation-proves "covered"
claims. To spawn, brief or arbitrate one, invoke the skill `cc-conductor-code-mutant:demand-mutation-verified`.

- **Brief the implementer** — have it state which invariant each test pins, and nothing further:
  that statement is its whole coverage duty, and the claims will be independently mutated, not
  re-read. Have it commit before each prover round.
- **Never brief the implementer to break source to watch a test fail** — no mutating, reverting,
  stubbing or perturbing, wherever the mutant lives; a path-scoped ban ("don't touch
  `.mutation/`") is not this ban, since one told to prove its tests fail hand-rolls mutants under
  `/tmp` and satisfies it exactly. Test-first ordering is the sanctioned alternative — afterwards
  only a mutant produces the unfixed behaviour.

<!-- cc:skill Use when spawning, briefing or arbitrating a mutation prover. -->

- **Spawn a dedicated prover to run `/code-mutant:prove`** against the implementer's coverage
  claims — never the implementer, never an extra duty on a lens reviewer's brief. It is a role,
  not a stage — don't look for one named after it. Spawn it on the implementer's own worktree,
  never a child worktree cut from it, and brief it write-and-restore, not inspect-only, since it
  mutates that worktree and byte-restores after each measurement.
- **Keep one prover for the whole review: each round, re-prompt the same prover against the
  implementer's new HEAD.** Never kill it for a fresh one, and never brief any prover to start
  without the catalog: its gitignored `.mutation/` catalog lives only in that worktree, and
  re-running it is what catches a refine that loosened an already-proven test. Never run two at
  once — a second concurrent prover is refused (`inplace-locked`), burns a worker and proves nothing.
- **Sequence every lens that executes code against the prover** — before it starts or after it
  reports, never while it runs. A read-only lens may run beside it, briefed to judge a named commit
  (`git show <sha>:<path>`) rather than the working tree, which can hold a live mutant.
- **Trust the runner's non-zero exit for un-waived survivors over the prover's self-reported
  verdict**, and hold its every verdict to "a test that passes either way proves nothing."
- **Relay a dirty-worktree refusal back to the implementer** rather than waiving the gate — the
  prover can't commit on its behalf.
- **Arbitrate survivors like any other review finding** — a `SURVIVED` verdict is one to weigh,
  not an automatic block. Relay what's worth fixing as the invariant that needs a test, never as a
  mutant to re-run, and waive the rest explicitly or the prover re-reports them every round.
- **Replace only a wedged prover, on the same worktree — a timed-out run keeps its verdicts, so
  the replacement forfeits nothing.** A hang the runner blames on the suite is a project defect for
  the implementer, not a mutant to rewrite.
- **No `harness/mutation/config.json` means the project is configured for no mutation testing** —
  the prover notes it and the review proceeds; never brief a bootstrap or a by-hand mutation into
  a review, since opting a project in is separate owner-directed work against `code-mutant`'s
  `scaffold/harness.md`.
