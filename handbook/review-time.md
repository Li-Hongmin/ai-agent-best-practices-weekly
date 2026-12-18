# The draft took five minutes. Why is the review queue full?

[Case 22: where time goes](../weekly/voices-atlas.md#case-22) · [Case 29: what counts as productivity](../weekly/voices-atlas.md#case-29) · [Download the example CSV](../practice/review-time.csv)

Ethan Mollick's November 27 and December 15 remarks in those cases raise two different questions: who has the expertise to check the work, and which work gets faster? The numbers below are our fictional example, not findings from those posts.

**If the reviewer is the bottleneck, measure what stays accepted per hour of review.** Track delivery time separately. A customer waits through the queue even when nobody is working on the ticket.

## Try the calculation before reading the answer

The CSV contains four matched tasks per workflow. All reached first acceptance. Each row follows one task through four non-overlapping stages: draft, waiting for a reviewer, active review by one person, and author corrections through first acceptance. Each task then had seven full days of follow-up. A `1` means it reopened at least once.

Copy this prompt and the CSV into a fresh chat. No installation needed.

```text
Audit the claim: “Draft time fell 75%, so we can promise 75% faster delivery.”
For each workflow report mean draft time, mean time to first acceptance,
and accepted tasks not reopened in seven days per active reviewer hour.
Keep the review minutes of reopened tasks in the denominator. Show the sums.
Flag missing follow-up or unmatched tasks. Do not infer cause or total cost.
```

<details>
<summary>Check your answer</summary>

- **Draft:** 20 minutes fell to 5. That saves 15 minutes per task.
- **First acceptance:** baseline `20 + 5 + 10 + 3 = 38` minutes. Assisted `5 + 15 + 12 + 5 = 37`. Ten extra minutes in the queue, two in review and two in corrections used up all but one minute of the draft saving.
- **Review capacity:** baseline `4 × 60 / 40 = 6` tasks per reviewer hour. Assisted `3 × 60 / 48 = 3.75`, down 37.5%. Assisted T3 reopened. Counting it as a success would give `4 × 60 / 48 = 5`. Dropping its review minutes would hide work already spent.

**Supported rewrite:** In these four matched examples, average draft time fell by 75%. First acceptance came one minute sooner on average, but fewer tasks stayed accepted per reviewer hour. Final resolution time after reopening was not measured.

</details>

## Decide what to change

For a delivery deadline, hold the other assisted averages fixed. At a 16-minute queue the two workflows tie at 38 minutes. Try releasing smaller batches to review and time the queue again. If waiting falls but reopenings persist, inspect one reopened task with a reviewer before expanding the pilot. A shorter queue alone cannot improve the reviewer-hour calculation.

For a staffing decision, record all follow-up labor and costs first. This worksheet excludes review after first acceptance and does not measure total labor productivity. Four fictional pairs cannot justify a staffing change.

## Use your own records

1. Copy the CSV and replace the examples with anonymous matched task IDs. Keep the same acceptance rule, work type and review standard. Record rejected and unfinished work separately; do not generalize from accepted work to the whole queue.
2. In a spreadsheet with the sample row order, use `=SUM(C2:F5)/4` for baseline mean minutes and `=COUNTIF(G2:G5,0)*60/SUM(E2:E5)` for baseline review capacity. Use rows 6–9 for assisted work. Adjust the ranges and divisor if you change the sample size. Use timestamps instead of adding overlapping stages.
3. Stop if required cells are blank, a workflow has zero review minutes, or the follow-up window is incomplete. Leave unknown outcomes blank rather than entering zero.

[Audit the wording of a report](audit-claim.md) · [Subscribe to audit-claim](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/commits/main/skills/audit-claim/SKILL.md.atom) · [Return to the problem index](README.md#cost-and-performance)
