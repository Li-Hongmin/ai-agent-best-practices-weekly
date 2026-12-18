# A skill update arrived. Will my report still work?

**If your report copies the fourth field into “What is missing?”, pause before installing this update.** In the old `audit-claim` protocol that field was `gap`. In the new one it is `evidence origin`. A report can look complete while telling the reader the wrong thing.

## Inspect the change without installing anything

We downloaded the public [research v0.8.0 ZIP](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/releases/download/v0.8.0/research-v0.8.0.zip) and [research v0.8.1 ZIP](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/releases/download/v0.8.1/research-v0.8.1.zip) on December 18, 2026. We checked ZIP integrity and compared both skill files in each download byte for byte with their tagged sources.

- `check-file-transform` was identical. Leave your copy alone if it matches the older release.
- The subscription list, questions and answer key were identical. Keep your existing feeds.
- `audit-claim` changed. Compare the [old version](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/blob/v0.8.0/skills/audit-claim/SKILL.md) with the [new version](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/blob/v0.8.1/skills/audit-claim/SKILL.md). The new instructions distinguish a direct observation from a reprint and insert `evidence origin` before `gap`. The new ZIP also adds an evidence exercise and revises the starter notes.

## Catch the silent error

Copy these two fictional rows into a **disposable copy** of your report. The fields are separated by vertical bars. Do not send the report.

```text
Errors halved because of the checklist | UNRESOLVED | N-17 row 4 | no control group
Errors halved because of the checklist | UNRESOLVED | N-17 row 4 | direct register | no control group
```

Check the “What is missing?” cell. If it says `direct register`, the report confused the source with the limitation. If the report rejects the new row, it has at least made the problem visible. For the new format, map the five named fields explicitly and reject unexpected shapes. Test blank fields and a claim containing a literal `|` too. A Markdown answer is not a reliable data format for unattended imports.

## Test the reasoning separately

In fresh sessions, give each version the same [fictional packet C](../practice/independent-evidence/reader-c.txt). For a manual comparison supply only the instructions between the front matter and `Test:`. Keep the same model and permissions, disable other skills, and keep the key out of both sessions. Save the answers before revealing which version produced each. Repeat with the order reversed.

<details>
<summary>What should survive the update?</summary>

Count two distinct declines. North and West have separate records. The West bulletin repeats the West register. Neither desk had a control group, so neither decline proves the checklist caused it. Do not reward a longer answer just for filling another column.

</details>

## Decide

- **Keep the old version** if the candidate drops a real observation, counts a reprint twice, or puts a source into the gap column. If the old version also fails, require manual review.
- **Test the new version in a separate workspace** if both checks pass and the extra provenance helps your work. Review any requested access before enabling it. A manual prompt trial cannot establish automatic selection.
- **Roll back** by removing only the candidate folder, restoring your saved copy to its original location, reloading, and rerunning the old row. Check reports produced since the change; restoring the skill cannot repair them.

We verified the packages and the field positions. The rows illustrate a possible failure, not an incident in a customer's system or a measured improvement in model accuracy.

[Subscription and installation guide](../SUBSCRIBE.md) · [Check automatic selection](test-a-skill.md) · [Research pack](../subscriptions/README.md#research)
