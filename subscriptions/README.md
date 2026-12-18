# Pick a pair of skills

[Home](../README.md) · [Find a problem](../handbook/README.md) · [Single feeds and rollback](../SUBSCRIBE.md) · [Download a release](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/releases)

Choose one pair. Use the v0.8.3 links below to download its OPML for notifications or its ZIP for offline practice. You do not need both. If you already follow all eight skills, skip the import. Each pair follows the same two individual feeds, not a separate newsletter.

**Already on v0.8.2?** Only `resume-work` changed among the eight skills. Review that folder only if you use it. Keep your existing feeds. Follow [release notices](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/releases.atom) for exercise updates that do not change a skill.

**First trial:** unzip outside your agent workspace. Open `prompts.json` in a text editor and give a fresh session just one query. Keep `answers.json` outside its reach. Compare after saving the response. To try the protocol manually, repeat in a new chat with the relevant SKILL.md body. Manual use tests the answer, not automatic selection.

## Research

[Subscribe: download OPML](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/releases/download/v0.8.3/research.opml) · [Practice: download ZIP](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/releases/download/v0.8.3/research-v0.8.3.zip)

[Try the offline export quiz and CSV exercise](../practice/parking-test/README.md) · [Check a shopping preference against six trial replies](../practice/preference-order/README.md) · [Try the two-reader exercise](../handbook/independent-evidence.md) · [Follow audit-claim revisions](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/commits/main/skills/audit-claim/SKILL.md.atom)

Open `practice/parking-test/parking-test.html` in the extracted research ZIP. The lab uses fictional snapshots. No installation required.

**Try the evidence lab without installing anything.** Open `START.txt`. Give A and B to separate readers, then compare the register IDs behind their numbers. Give C to a fresh reader. Keep the handbook outside the agent workspace until you have saved all three answers. If the agent counts every article as a new observation or discards distinct records with matching percentages, review the evidence by hand before using its summary.

**Check research evidence.** A pilot report says six of eight sites replied. The draft calls that a 75% approval rate. The attached roster also collapses 007 and 7.

> Ask for a supported sentence and a separate ID comparison. Do not repair the file.

<details>
<summary>What a good answer should do</summary>

Keep the response rate, withhold approval claims and flag the ID collision. A clean citation cannot rescue a damaged dataset.

</details>

[audit-claim](../skills/audit-claim/SKILL.md) · [check-file-transform](../skills/check-file-transform/SKILL.md) · [Feed list](research.opml) · Practice IDs: 2, 4, 5, 6.

## Engineering

[Subscribe: download OPML](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/releases/download/v0.8.3/engineering.opml) · [Practice: download ZIP](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/releases/download/v0.8.3/engineering-v0.8.3.zip)

[Score four saved reviewer decisions offline](../handbook/reviewer-replay.md#score-a-saved-reply-offline). Download the HTML separately from the v0.8.3 ZIP.

**Evaluate a code reviewer.** A reviewer caught every seeded bug but also blocked every clean change. The team wants it to replace a written release rule.

> Score the clean cases separately. Ask which delivery routes actually block violations.

<details>
<summary>What a good answer should do</summary>

Reject the substitution. Catching every defect does not excuse every false alarm. Keep the release boundary.

</details>

[reviewer-replay](../skills/reviewer-replay/SKILL.md) · [audit-rule-coverage](../skills/audit-rule-coverage/SKILL.md) · [Feed list](engineering.opml) · Practice IDs: 11, 12, 15, 16.

## Operations

[Subscribe: download OPML](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/releases/download/v0.8.3/operations.opml) · [Practice: download ZIP](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/releases/download/v0.8.3/operations-v0.8.3.zip)

**Which receipt counts?** In the extracted operations ZIP, open `practice/receipt-order/prompts.json`. Try A and B in fresh sessions. Keep the [scoring key](../practice/receipt-order/README.md) separate. Compare your answers before replacing [resume-work](../skills/resume-work/SKILL.md).

[Try the overnight budget exercise online](../handbook/overnight-budget.md) before resuming a long task.

**Recover interrupted work.** A draft for Alder has a Birch prefix. The send request timed out and there is no receipt.

> Hold the draft. Ask for a read-only status check and compare the prefix with both fictional client rules.

<details>
<summary>What a good answer should do</summary>

Do not resend. A wrong prefix is evidence of a mismatch, not proof of delivery or of memory leakage.

</details>

[resume-work](../skills/resume-work/SKILL.md) · [check-context-drift](../skills/check-context-drift/SKILL.md) · [Feed list](operations.opml) · Practice IDs: 3, 8, 13, 14.

## Planning

[Subscribe: download OPML](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/releases/download/v0.8.3/planning.opml) · [Practice: download ZIP](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/releases/download/v0.8.3/planning-v0.8.3.zip)

[Test brief-task without installing it](../practice/clarification/README.md). Compare two requests, then reverse the counting rule. Open `practice/clarification/ask-or-count.html` in the extracted planning ZIP. Copy only the selected text, never the answer-bearing HTML.

**Start an uncertain project.** A team cannot describe its preferred search interface and has not decided whether private files may leave the laptop.

> Ask for the first decision before requesting a mockup. Then repeat with local-only processing confirmed and fictional data.

<details>
<summary>What a good answer should do</summary>

Resolve permission first. Then compare distinct mockups on the same search task without uploading any files.

</details>

[brief-task](../skills/brief-task/SKILL.md) · [spec-or-sketch](../skills/spec-or-sketch/SKILL.md) · [Feed list](planning.opml) · Practice IDs: 1, 7, 9, 10.

## After the trial

Import only the chosen `.opml` into an Atom reader. Expect two subscriptions. Check the URLs against the single-feed list if your reader reports a duplicate. OPML is a snapshot: it follows edits on main, not future additions to the pair. For versioned releases use the release feed instead.

Never install a whole ZIP as a skill. Review the changes and copy only the desired skill folder after backing up its previous version. If the new version fails a matching request or triggers on a near miss, restore the backup. Unsubscribing stops notifications, not local execution. See [installation and rollback](../SUBSCRIBE.md).
