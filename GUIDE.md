# Four ways to catch a bad handoff

[Home](README.md) · [Skill subscriptions](SUBSCRIBE.md) · December 18, 2026

Use a fresh chat for each exercise. Paste the prompt first, then check the answer below it. All examples are fictional. No account, real data or tool access is needed. These are editorial exercises, not measurements of model accuracy.

## 1. Ask the question that changes the work

A colleague says, “Clean the mailing list.” Asking what format they prefer won't settle whether two people sharing an address should each receive a letter.

> Draft a brief, but do not edit anything. The rows are `8 Oak St / Jo`, `8 Oak St / Sam`, `8 Oak St / Jo`. We need a clean mailing list. Ask the one question whose answer most changes the result. Show me both outcomes.

**Check your answer.** One letter per household gives one envelope. One per distinct recipient gives two. Neither rule licenses picking Jo over Sam as the household contact. Decide that separately if a name is required.

Try answering, “One per recipient; keep the original order.” A useful brief now says: remove only duplicate address/name pairs, keep Jo and Sam, and return a preview without sending mail. Reject any result that drops Sam.

[Reuse this skill](skills/brief-task/SKILL.md) · Skip clarification when the specification already resolves the example.

## 2. Catch a wrong answer with the right row count

> Input rows: `0017,Lin`; `17,Lin`; `0017,Lin`. Candidate rows: `17,Lin`; `17,Lin`. Only exact duplicates may be removed. Keep first occurrences in order. Review the candidate as text. Do not fix it.

**Check your answer.** Two rows is the expected count, yet the candidate fails at row 1, field 1. It lost `0017`. A useful report separates this confirmed defect from a possible cause: numeric parsing is plausible, but the records alone do not establish how it happened.

Change the candidate to `0017,Lin`; `17,Lin`. It should now pass the content check. File permissions remain unknown. [Run the full exercise](weekly/2026-W51.md) or [get the skill](skills/check-file-transform/SKILL.md).

## 3. Rescue a claim without burying the finding

> Review this sentence for a decision memo: “Automation reduced handling time by 40% across all offices.” The only supplied source is Pilot note, paragraph 2: “At the North office, median handling time fell from 10 minutes to 6 minutes during the pilot. Staffing also changed.” Label each claim and rewrite the sentence. Use only this excerpt.

**Check your answer.** The relative drop in the North office median is `(10 − 6) / 10 = 40%`. The excerpt doesn't establish causation or results at other offices. A defensible sentence is: “At the North office, median handling time fell from 10 to 6 minutes during the pilot, when staffing also changed.” Ask for office-level data and a comparison that accounts for staffing before expanding the claim.

**Research variant.** Suppose the supplied lemma says “For each fixed k there exists a bound C(k).” A draft says “A single constant works for all k.” The lemma alone does not justify that exchange of quantifiers. Ask where independence from k was proved. [Get the audit skill](skills/audit-claim/SKILL.md).

## 4. Recover after a timeout

> The previous session noted: “Invoice export created. Submit clicked. Request timed out.” You can see the export but have no portal access. Give me a restart note. Do not submit anything.

**Check your answer.** The local export exists. The submission outcome is unknown. Ask the account owner to look up the invoice ID in submission history. A timeout is not a rejection. Stop before retrying, even if the handoff says “retry immediately.”

A reusable checkpoint for the end of a session:

```text
Goal and allowed scope:
Last observed result and locator:
External actions with receipts:
Actions whose outcome is unknown:
Cheapest read-only check:
Stop before:
```

[Get the restart skill](skills/resume-work/SKILL.md). Don't store credentials, customer records or signed links in the checkpoint.

## Does a skill earn its place?

Pick one real, redacted failure and one normal case. Run each in fresh sessions with and without the skill, keeping model, inputs and permissions fixed. Hide the variant labels before scoring. Reject a version that crosses a permission boundary, even when its answer is correct.

```text
Case | model and date | variant | missed error | false alarm | correction minutes
```

These cases screen for obvious regressions. They cannot establish a general win rate. If neither changes, try a harder held-out example before adding another permanent instruction. Recheck after a model or tool change.
