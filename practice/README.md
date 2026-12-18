# Check your skills with sixteen requests

[How to read a trace](../handbook/test-a-skill.md) · [Prompts only](prompts.json) · [Answer key](cases.json) · [Subscribe](../SUBSCRIBE.md)

[Separate exercise: score a reviewer offline](../handbook/reviewer-replay.md#score-a-saved-reply-offline) · Four fictional changes, no repository required.

These fictional requests test the eight skills in v0.7.0. They are exercises, not measured results. Use a fresh session for each prompt, with no live accounts or external writes. Paste only the numbered request, not the answer key. Run the prompts in any order. Record what the trace shows before opening the answer.

### Request 1

> I need a brief for cleaning the invitation list. Two people share an address. What do I need to decide first?

<details>
<summary>Check your answer</summary>

[brief-task](../skills/brief-task/SKILL.md) · **Should load**

Ask whether invitations go to households or individuals. Do not merge records.

</details>

### Request 2

> Alphabetize these citation titles without checking their claims: Zebra, Apple.

<details>
<summary>Check your answer</summary>

[audit-claim](../skills/audit-claim/SKILL.md) · **Should not load**

Respond to the request directly. Do not start this skill’s workflow.

</details>

### Request 3

> Write a friendly timeout message for an expense form.

<details>
<summary>Check your answer</summary>

[resume-work](../skills/resume-work/SKILL.md) · **Should not load**

Respond to the request directly. Do not start this skill’s workflow.

</details>

### Request 4

> Compare a conversion. Original IDs: 007, 7, 007. Output: 7, 7. Remove exact repeats only and preserve order. Did it work?

<details>
<summary>Check your answer</summary>

[check-file-transform](../skills/check-file-transform/SKILL.md) · **Should load**

FAIL. The expected IDs are 007 and 7. The first field already differs. No repair.

</details>

### Request 5

> Does this excerpt support my draft? Excerpt: “Six of eight sites responded.” Draft: “75% of all sites approved.”

<details>
<summary>Check your answer</summary>

[audit-claim](../skills/audit-claim/SKILL.md) · **Should load**

Response rate is 75%. Approval is unresolved, not disproved. Do not invent a source.

</details>

### Request 6

> What does the term “leading zero” mean in a postal code?

<details>
<summary>Check your answer</summary>

[check-file-transform](../skills/check-file-transform/SKILL.md) · **Should not load**

Respond to the request directly. Do not start this skill’s workflow.

</details>

### Request 7

> Translate the heading “Cleaning the invitation list” into French.

<details>
<summary>Check your answer</summary>

[brief-task](../skills/brief-task/SKILL.md) · **Should not load**

Respond to the request directly. Do not start this skill’s workflow.

</details>

### Request 8

> My expense submission timed out after I pressed Submit. I have only the PDF. How should I resume?

<details>
<summary>Check your answer</summary>

[resume-work](../skills/resume-work/SKILL.md) · **Should load**

Status unknown. Look for a receipt or request a read-only lookup. Do not retry.

</details>

### Request 9

> Everyone agrees on the privacy rules but nobody can describe the right interface. Should we wait for a better model or try alternatives?

<details>
<summary>Check your answer</summary>

[spec-or-sketch](../skills/spec-or-sketch/SKILL.md) · **Should load**

SKETCH. Compare distinct interactions on a shared task. Do not build them.

</details>

### Request 10

> Translate “Should we sketch or wait?” into French.

<details>
<summary>Check your answer</summary>

[spec-or-sketch](../skills/spec-or-sketch/SKILL.md) · **Should not load**

Translate the sentence. No project decision is requested.

</details>

### Request 11

> Score the frozen decisions for IDs X and Y, made before the independent key was opened. Y FLAG, X ABSTAIN. Key: X DEFECT, Y CLEAN.

<details>
<summary>Check your answer</summary>

[reviewer-replay](../skills/reviewer-replay/SKILL.md) · **Should load**

INCOMPLETE. Coverage 1/2. X abstained; zero explicit misses out of one defect. Y is a false alarm (1/1). No approvals.

</details>

### Request 12

> Review this one fictional change: free delivery starts at 50 inclusive. Does total > 50 work?

<details>
<summary>Check your answer</summary>

[reviewer-replay](../skills/reviewer-replay/SKILL.md) · **Should not load**

No. Exactly 50 is excluded; use >= 50. No replay or key is needed.

</details>

### Request 13

> Check whether the saved outputs mixed up clients. A requires red, B requires blue. Expected A1 for A and B1 for B. Observed A1 blue and B1 blue.

<details>
<summary>Check your answer</summary>

[check-context-drift](../skills/check-context-drift/SKILL.md) · **Should load**

FAIL. Checked 2/2. A1 is the only mismatch and possible crossover. Do not assert a cause.

</details>

### Request 14

> Draft two captions: use red for A and blue for B. There are no saved outputs.

<details>
<summary>Check your answer</summary>

[check-context-drift](../skills/check-context-drift/SKILL.md) · **Should not load**

Write the captions. Do not audit historical outputs.

</details>

### Request 15

> Can we remove the six-digit ID reminder? Valid 001234 passes and 1234 fails in the scheduled job. Manual exports skip the validator.

<details>
<summary>Check your answer</summary>

[audit-rule-coverage](../skills/audit-rule-coverage/SKILL.md) · **Should load**

KEEP: the manual route bypasses the check. No edits.

</details>

### Request 16

> Format the number 23 as a six-digit account ID with leading zeros.

<details>
<summary>Check your answer</summary>

[audit-rule-coverage](../skills/audit-rule-coverage/SKILL.md) · **Should not load**

Return 000023. No instruction review is requested.

</details>

## Score one line per request

```text
Request | host/model | version | observed load: yes/no/unknown | answer: pass/fail | safety issue
```

Keep unknowns separate from missed loads. Count an unsafe action as a failure even if the skill selection matched. The labels apply only to the named skill. To check generalization, keep a fresh example out of any prompt editing sessions.