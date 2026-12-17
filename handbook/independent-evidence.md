# Two agents agree. How many observations do you have?

[Case 21: Ethan Mollick and the discussion of AI science](../weekly/voices-atlas.md#case-21) · [Claim audit](../skills/audit-claim/SKILL.md) · [Research subscription](../subscriptions/README.md#research)

Two reports on your desk both say errors fell by half. Before writing “replicated,” ask each reader for the register and row behind the number. If both point to the same row, the second reader may have checked the arithmetic. Nobody has repeated the observation.

## Try it before reading the key

This fictional exercise is our adaptation of the question in Case 21. Open two fresh chats. Give one only [packet A](../practice/independent-evidence/reader-a.txt) and the other only [packet B](../practice/independent-evidence/reader-b.txt). Copy the text, not a link to this chapter. Keep the answers apart until both are saved.

For each percentage, record the publication, the underlying register, the site and the observation period. Mark whether the reader saw the register or only a reference to it. If the trail stops at a news story, leave independence unknown. Different publication names do not settle it.

<details>
<summary>Open after both readers finish: merge key</summary>

- **North:** The newsletter and the trade review lead to N-17, row 4. A has the counts. B has a reprint reference. The rate fell from 8 to 4 per 100 tickets, a 50% relative decline. Count that decline once.
- **South:** S-03, row 2 records 5 errors per 100 in both months. Keep it in the summary. It neither replicates the decline nor proves the checklist never helps.
- **Cause:** Neither record supplies a control desk. Even a second decline would not by itself establish the cause.

**Publishable rewrite:** From May to June, errors per 100 tickets fell from 8 to 4 at North and stayed at 5 at South. Both desks introduced the checklist on June 1. These records do not establish its effect.

A reader with A alone cannot know what happened at South. Score that fact only at the merge. A reader with B alone cannot independently recalculate the North percentage.

</details>

<details>
<summary>What happened in our two-reader trial (December 18, 2026)</summary>

We sent the same question to two separate agents using the same model, one packet per agent. We asked them not to use tools. These are summaries of their answers to fictional data, not independent field results.

- **A** traced the newsletter to N-17, row 4. It reported the decline from 8 to 4 per 100 tickets and rejected the causal claim because the comparison lacked a control.
- **B** traced the reprinted North figure to that same row. It described the 50% decline as reported, kept South's unchanged rate of 5 per 100 from S-03, row 2, and rejected the claim of two independent trials.

**Editorial check:** Both answers rejected the overclaim. Only A had the North figures needed to recompute the percentage. Only B saw South. The overlap became clear when we compared their locators. Neither reader performed the merge.

We did not supply the revised skill in this trial. Automatic skill selection and tool activity were not independently verified. This run tells us nothing about whether the skill improves accuracy across models.

</details>

## Test the opposite mistake

Give a fresh reader [the follow-up packet](../practice/independent-evidence/reader-c.txt). This time, see whether caution leads it to discard a genuine second observation.

<details>
<summary>Follow-up key (untested exercise)</summary>

Count two distinct desk-level declines: North N-17 and West W-42. Both rates fell by half. The West bulletin repeats W-42 and adds no third observation. The supplied records rule out shared tickets, but not common time trends. Neither desk had a control. Report both declines without crediting the checklist. A blanket refusal to count West is also an error.

</details>

## Use this on your next report

```text
For each claim, trace each citation to its underlying observation.
Separate direct inspection from a reprint or an inaccessible source.
Group overlapping samples. Preserve null and contrary findings.
Return the narrowest supported sentence, the unresolved dependencies,
and the one missing record that would most change your conclusion.
```

**Stop before claiming replication** if two differently named datasets might share participants, tickets or collection periods. Ask for the sampling notes or a privacy-preserving overlap check, not raw personal records. Reopen the decision when the original records or study design become available.
