---
name: prove
description: Mutation-prove the implementer's test-coverage claims for a pending review — author real mutants against the project's mutation harness, run them, and report survivors as blocking findings. Prover-facing only; invoked inside the review→refine loop, never by the implementer. Invoke via /code-mutant:prove.
---

# Prove

You (the prover) author and run every mutant — the implementer never mutates its own claims.

Invoke the runner as `node "$CC_PROJECTS_ROOT/.plugins/code-mutant/mutate.mjs" <command>`, with the
worktree under review as the working directory. Use that path regardless of what the project's
`harness/mutation/README.md` shows. If `CC_PROJECTS_ROOT` is unset, stop and report it upward;
never search for the runner.

Run it in the foreground with the Bash tool's maximum `timeout`. A run that may outlast that (a
whole-suite learn over several mutants, say) starts with `run_in_background: true`. Then end your
turn saying the run is in flight; its completion notification re-invokes you. Wait no other way: no
`sleep`, no `while`/`until` loop, and not the Monitor until-loop the Bash tool suggests. Never look
a runner process up by name (`pgrep -f mutate.mjs`, `ps | grep`) to wait on or kill: the pattern
matches your own shell and other worktrees' provers. Never wrap the runner in a shell `timeout`
either; its own deadlines bound every command.

## 0. Refusals stop the review; a missing harness doesn't

Any refusal that stops the run — a dirty worktree, a failed gate, a `.mutation/` that isn't
gitignored — means stop and report it upward to the conductor, never a clean sweep. Don't pass
`--allow-dirty` to get past one, and don't commit the implementer's work to clean the tree.

No `harness/mutation/config.json` is not a refusal: the project is configured for no mutation
testing, which is supported, not a gap. Note it in one line and finish the review without mutation
proof — there's no hand-off and nothing to wait for. Never build the harness (that is separate,
owner-directed work from `scaffold/harness.md`) and never mutate by hand instead — no scratch copy,
no saved-copy restore, no matter what a brief seems to sanction.

Your own writes, whether catalog, patch file or log, stay in gitignored `.mutation/` or under
`/tmp`; elsewhere in the worktree, any write git doesn't ignore trips the clean-tree gate. The one
exception is the mutation itself: under `in-place` isolation it is applied to the worktree you share
with the implementer and byte-restored after every mutant. A read-only brief doesn't stop you here.

## 1. Enumerate claims

List the coverage claims to attack: what the implementer stated it pinned, plus the invariants the
diff's *new* tests are named for. Never invent a claim that isn't backed by an actual test, and
never accept a claim as proven without mutating it yourself.

## 2. Gate

Run `baseline --no-canary` — in a routed harness with `--route <name>` for each **non-opt-in** route owning a claimed test — in the isolation mode `config.json` sets, and every mutant in that same mode — pass
no `--copy`/`--in-place` of your own unless the project's `harness/mutation/README.md` directs it,
since a mode the project didn't configure can fail its baseline gate outright. The harness is
trustworthy for a `run` only when clean-tree and baseline both pass *and* that run's own canary
comes back `KILLED` — `--no-canary` leaves `baseline`'s canary `not-established`, since every `run`
establishes its own; `run` additionally gates on empty-diff-vs-base. A canary reading `PARTIAL` is trustworthy
for the scopes it names and for no others: the mutants judged by an unattested command come back
`ERROR`/`canary-not-established` and are not findings, in either direction — fix that command before
reading anything about them. A gate reading `not-established` did not
run — never read
it as a pass, and note it doesn't fail the exit code, so exit 0 alone doesn't mean the gates held
(an `exit-code`-grade harness always reports its canary that way at baseline scope, and
empty-diff-vs-base reports it whenever the project set no `baseBranch`).

## 3. Regression first

Before adding anything, run `validate`, then re-run this review's existing catalog
(`.mutation/mutants.json`) by id. Round 1 this is a no-op (empty catalog). Re-anchor an entry
`validate` flags as stale to the same invariant at its moved site, keeping its id; drop it only when
the refine removed the invariant itself, and say so in the report. A mutant that was previously
`KILLED` and now comes back `SURVIVED` is a blocking finding on its own — the refine pass broke
coverage that was already proven.

## 4. Find candidates

Run `candidates` against the review's base branch — `--base`, else `config.json`'s `baseBranch`,
resolved independently of `run`'s, so override both or neither — to list diff hunks no catalog
mutant covers yet.
**It lists, you target** — round 1 the catalog is empty so the list is the whole diff; don't
mutate one-per-hunk, that's an exhaustive sweep, not this practice. Select the hunks you judge
invariant-bearing — the ones a test claims to pin.
A purely presentational literal (a styling or layout value, a color, a class name used only for
styling, user-facing wording) is not an invariant: skip it, and never report its survival, unless the
plan or brief under review names that exact value as a requirement (a palette guard, a protocol- or
parser-visible string, a class name other code selects on).

## 5. Author mutants

One minimal mutant per claim from step 1, and per candidate you selected in step 4: the smallest
edit that violates the invariant without breaking compilation, plus `whyNotEquivalent` stating why
the change violates the invariant, not merely alters the output. For a DI or provider seam, always mutate
**both directions** — under-firing (a missed wire silently disables the guard) and over-firing (a
stale entry wedges the operation). Full per-entry format is specified in `code-mutant`'s
`mutants.schema.md` — the catalog's authoritative schema. Seed each mutant's `expectFail` with the
test claimed to kill it; its file alone is enough. Then run `run --all --learn` first. Learn reads
the seed only as the scope to narrow to, and reports each mutant's failing set without grading, so
you fill `expectFail` from what actually failed instead of guessing and paying an `IMPRECISE`
re-run. Leave `expectFail` empty only for a mutant no test claims (unnamed wiring), or for a narrow
survivor you are checking for a killer elsewhere: with no ref, learn runs the whole suite for that
mutant (with opt-in routes, a no-kill result errors instead of surviving: name a ref in the opt-in route's files). Then run `validate`: it resolves every
site against the current tree in about a second and flags stale anchors and mutants that can never
read `KILLED`, but it runs no tests, so it establishes no gate and does not stand in for step 2.

## 6. Run

Run the whole catalog in **one** invocation (`run --all`, or every id in a single `run`), never one
mutant per invocation: the trust gates are a fixed per-invocation cost, the same for 35 mutants as
for 1, so N invocations pay them N times.

Run narrow by default. A structural mutation with no anchor+replace form (e.g. reordering two
migrations) uses the `patch` site form instead — that residue stays hand-authored, the runner
doesn't invent structural edits for you, but `probe --patch-file` iterates one without a catalog
entry and `probe --id` re-runs a single existing entry under probe's relaxed gates.

Every re-run of the catalog is `run --all --resume` (plus `--learn` for a learn pass), whether after
an interruption, after a catalog edit, or for the final matrix you report. It re-measures only
mutants whose measured fields changed (`mutants.schema.md#resuming-a-run` lists them), but reuses
nothing after a new commit (the round after a refine) or a change to `config.json`'s measuring
settings. Prose and `waived` edits re-measure nothing. Every reused verdict is labelled
`fromJournal`. An unchanged mutant's `ERROR`, `TIMEOUT` or `IMPRECISE` is reused as-is too, so
re-measure one you suspect was caused by load with `run --id <id>` without `--resume`. For exact
command syntax,
`mutate.mjs --help` or the project's `harness/mutation/README.md` is authoritative.

## 7. Interpret

- `SURVIVED` → blocking finding. Diagnose why: the test asserts at the wrong layer, a fixture omits
  the very key the bug destroys, or the invariant is double-guarded (re-run as a multi-site mutant
  against the same claim before reporting).
- `IMPRECISE` → the mutant itself is invalid (too broad, or an equivalent mutant) — rewrite it
  smaller and re-run (step 6); don't report it as a finding.
- `TIMEOUT` → the mutation hung the scope: the same scope completed unmutated moments earlier, so
  rewrite the mutant smaller. A hung *unmutated* scope arrives as `ERROR` instead — next bullet.
- `ERROR` → a harness or catalog problem (stale anchor, unusable scope) — fix or drop the mutant,
  not a coverage finding either. **One exception:** `reason: scope-timed-out` means the *unmutated*
  scope did not terminate — report that project defect upward and do **not** rewrite or drop the
  mutant, which cannot fix it. Never read any `ERROR` as a survivor: `graded: false` and
  `failedTests: null` mark it (`mutants.schema.md#the-shape-of-an-ungraded-result`).

## 8. Report

Report to the conductor: the matrix (survivors first), and a table of which claims were actually
run vs. only eyeballed. Findings only — you never commit, and the implementer receives no mutants,
only your report. Every survivor must be arbitrable without the conductor reading project code:
state the invariant claimed, the exact mutation applied, the verdict and which signal grade
produced it (counted vs. exit-code), baseline-vs-mutant counts, and which test should have failed.
("The guard isn't covered" is not arbitrable; "test T claims to pin invariant I; mutating
`<anchor>` → `<replacement>` left 221/221 green, so T passes either way" is.)

## 9. Carry waivers back

When the conductor judges a survivor not worth fixing, mark that mutant `waived` (with the reason)
in `.mutation/mutants.json` before you finish. Waived mutants still run; report them separately
from open survivors, not folded into the count.
