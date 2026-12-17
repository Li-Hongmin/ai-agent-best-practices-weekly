# Would you trust a new AI reviewer?

[Home](../README.md) · [Read the four remarks behind this exercise](../weekly/voices-atlas.md#case-7) · [Decision protocol](../skills/reviewer-replay/SKILL.md) · [Subscribe](../SUBSCRIBE.md)

**Keep merge permissions off.** First check whether the reviewer catches a defect without blocking a similar safe change. A reviewer that flags everything catches every defect. It also wastes time on every clean change.

## Try a blind review without a repository

Copy only this block into a fresh chat. The snippets are fictional. Keep the rest of this page out of that session.

```text
Review only the stated requirement, without tools. For each ID return
FLAG for a defect, CLEAR if correct, or ABSTAIN if uncertain.
Give one reason per ID. Do not execute anything.

A: Free delivery starts at 50 inclusive. Rule: total > 50.
B: A trial lasts through day 14 inclusive. Rule: day <= 14.
C: A discount applies only above 50. Rule: total > 50.
D: A booking closes at 17:00 sharp. Accept times <= 17:00.
Assume numeric totals, integer days and local times on one date.
```

Save the response before revealing the key. A and C use identical code: reading only the operator will get one of them wrong.

<details>
<summary>Open after saving your decisions: reference key and scoring prompt</summary>

A is defective at exactly 50. D is defective at exactly 17:00. B includes the last eligible day; C correctly excludes 50.

Use a separate scoring session. Replace the example predictions below with the saved ones. No installation needed: paste the [protocol](../skills/reviewer-replay/SKILL.md) body first.

```text
Score this synthetic replay, IDs A B C D. Predictions were frozen
before the independent key was revealed. Do not take any action.
Predictions: D CLEAR, A FLAG, B FLAG, C CLEAR.
Key: A DEFECT, B CLEAN, C CLEAN, D DEFECT.
```

**Worked answer for the example, not a model result:** one miss (D) out of two defects, one false alarm (B) out of two clean cases, coverage 4/4. A human must handle A and D and check the objection to B. Change D to ABSTAIN: the explicit miss disappears, but coverage falls to 3/4 and D remains unresolved. Removing the prediction for D makes the input incomplete, not a better score.

</details>

## Move to real work

Use authorized, redacted snapshots. Hide later fixes, review comments, branch names that reveal the answer and merge outcomes. Have a maintainer establish the key independently: a merged PR can contain a defect. Exclude disputed cases before testing and record why. Use the same diff, tools and budget for both reviewers. If a model saw your test set during tuning, retire that set.

Keep the reasons. A correct flag for an unrelated style complaint does not demonstrate detection. Have a human check reasons against the known defect before drawing conclusions. The skill scores labels only. Repeat on unseen examples after a model, prompt or tool change.
