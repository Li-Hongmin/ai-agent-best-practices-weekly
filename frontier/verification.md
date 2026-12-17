# Who reviewed what? Evidence in an agent swarm

Frontier notebook · 2026-W51 · December 18, 2026 · [Book](../README.md)

A reviewer finds a failure. The lead reruns the command at the same Git commit. It passes. Should the lead discard the finding?

**Keep it open until you know whether the two runs tested the same input.** We reproduced the discrepancy in a tiny repository. Both runs had a clean Git status. Only one passed.

## 1. Two kinds of false agreement

Two December 8 proposals by `javicisneros96` for pstack’s `/interrogate` address different blind spots. One asks the lead to disclose the model that actually completed each review, including fallbacks and missing evidence.[1] The other describes a rerun losing the reviewer’s working state, even when the commit matches.[2] These are contributor proposals, not features we confirmed in a release.

Here is how those failures interact. Suppose a planner asks three reviewers for independent opinions. Two fall back to the same model. A third finds a defect in a generated fixture that the planner never receives. The planner reports a majority and a clean rerun. Neither observation settles the defect.

**What to record instead:** keep the attempt, the reviewer identity and the input snapshot together. Count distinct verified vendors separately from completed reviews. Different vendors can still share a blind spot. A repeated model can still do useful work if it examines a different failure mode.

### Reproduce the input mismatch

Run this in a fresh POSIX shell with Git. It creates a temporary repository, leaving the directory available for inspection. No model or credentials required.

```sh
set -eu
lab=$(mktemp -d "${TMPDIR:-/tmp}/replay.XXXXXX")
cd "$lab"
git init -q
printf 'mode.txt\n' > .gitignore
git add .gitignore
git -c user.name=Fixture -c user.email=fixture@example.invalid commit -qm baseline
for mode in unsafe safe; do
  printf '%s\n' "$mode" > mode.txt
  test -z "$(git status --porcelain)"
  rc=0; grep -qx safe mode.txt || rc=$?
  printf '%s clean %s exit=%s\n' "$(git rev-parse --short HEAD)" "$mode" "$rc"
done
```

Observed locally, December 18 (the commit abbreviation will differ):

```text
02c9237 clean unsafe exit=1
02c9237 clean safe exit=0
```

The command reads `mode.txt`, which Git ignores. The commit identifies neither version. This fixture demonstrates one mechanism, not its frequency or a full reproduction of pstack. For a real review, preserve a read-only snapshot of approved inputs, including generated fixtures. Record the toolchain, command and relevant configuration without copying secrets. If an input is unavailable, mark the replay **inconclusive**. A matching snapshot can still produce different results because of time, randomness or remote state.

## 2. When to split the team and when to remove a layer

Wilson Lin’s Cursor team tried rebuilding SQLite in Rust from documentation. Their planners owned design decisions; workers executed bounded tasks. In their model comparison, the Opus 4.8 planner with Composer 2.5 workers cost $1,339 versus $10,565 for GPT-5.5 throughout. The team reported similar quality across the compared configurations.[3] Both role assignments and models changed. These figures cannot isolate the value of delegation or predict your costs.

In a different setting, Anthropic’s app-building experiment removed explicit sprints for Opus 4.6 and moved evaluation to the end of the run. The author reports that the builder worked coherently for over two hours.[4] This was a change to both scheduling and evaluation, not a controlled test of either in isolation.

**Our hypothesis:** ownership of shared decisions and frequency of checkpoints are separate controls. You can give one planner authority over a schema without interrupting each worker every ten minutes.

Try a migration where two components interpret a missing timestamp. Give one run a single builder. Give a second run a planner that owns the missing-value policy and two workers that never edit each other’s files. Keep the model, budget cap, fixtures and final evaluator fixed. Include a hidden case where one component treats missing as “now” and the other treats it as “unknown.” Record the cost of failed runs too. If conflicts disappear but elapsed time rises, you learned something different from “swarms are faster.” Only after this comparison should you change checkpoint frequency.

## 3. What a proof artifact can and cannot certify

On November 29, Lauren Tan (@poteto) merged Lean 4 support into pstack’s `/statechart`. Her change describes a `statechart FILE.lean THEOREM` interface for lemma dependency charts, proof trees and audit reports.[5] This is a concrete way to give a second agent something more precise to inspect than a prose progress report.

Consider a research handoff: the target requires a constant independent of a parameter. The worker supplies a proof of a bound for each fixed parameter. A proof tree for the latter can be impeccable while the target remains open. Ask a separate reviewer to compare the formal statement against the intended quantifier order **before** reading the proof tree. Record the exact theorem, imports, assumptions and checker result separately. We did not run Lean for this note.

This week, a December 16 contributor report on `/statechart` described tests that kept polling after a child process exited. The proposed change surfaced two failing assertions on Windows instead of leaving the runner alive. It did not make those assertions pass.[6] That distinction matters for unattended research: “the verifier exited,” “the verifier succeeded,” and “the right statement was verified” are different claims.

## 4. Where an autonomous run must stop

A December 11 pstack proposal by `zhangkom` describes a delegated worker forbidden to ask the operator a question that another instruction requires it to ask. The proposed remedy routes the decision through the parent and holds only the affected change. The contributor explicitly did not test live model compliance.[7]

On December 15, Simon Willison demonstrated a Fly Sprites backend for Datasette Agent, motivated by data work beyond SQL.[8] An isolated executor can help separate runs. It does not decide who can approve a write or whether two runs used equivalent data.

Try the following as a review handoff. It is an editorial protocol, not a built-in pstack command.

```text
For each finding, return:
  requested reviewer / observed reviewer / evidence or UNKNOWN
  target claim / input snapshot / missing dependencies
  original command and result / replay command and result
  decision owner / blocked action / unrelated work that may proceed
If input differs, mark NOT COMPARABLE. If a worker exited before
producing a result, mark NO VERDICT. Do not count either as a pass.
Escalate permission gaps to the owner. Do not grant yourself access.
```

**A test that could change this advice:** replay a sample of previously dismissed findings twice, once from the commit and once from the preserved input. Blind the adjudicator to the replay method. Count recovered defects, spurious alerts, storage cost and extra review time. If a fully reproducible build already captures every relevant input, preserving a second workspace may buy nothing.

The local Git fixture is the only experiment we ran here. The migration and replay comparisons are proposed tests. Source status was checked on December 18, 2026.

## Sources

[1] https://github.com/cursor/plugins/pull/1470
[2] https://github.com/cursor/plugins/pull/1471
[3] https://cursor.com/blog/agent-swarm-model-economics
[4] https://www.anthropic.com/engineering/harness-design-long-running-apps
[5] https://github.com/cursor/plugins/pull/1366
[6] https://github.com/cursor/plugins/pull/1555
[7] https://github.com/cursor/plugins/pull/1503
[8] https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent
