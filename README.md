# AI Agent Best Practices Weekly

[Find a problem: 29 practical checks](handbook/README.md) · [Choose a two-skill pack](subscriptions/README.md) · Research, engineering, operations or planning. Try the exercises before installing anything.

**[The receipt is real. Is it for this submission?](weekly/receipt-map.md)** · Check the revision before retrying.

**[xQc: give the agent a parking test](weekly/xqc.md)** · Four habits from a live build. [Try the offline export quiz](practice/parking-test/README.md#try-it-without-python-or-an-agent).

**[Lauren Tan: which problem are we naming?](weekly/reframe.md)** · [Ask or count? Try the offline quiz](practice/clarification/README.md#offline-quiz).

## Four-week special · November 20 to December 17, 2026

[![Four excerpts from this week](weekly/voices-atlas.png)](weekly/voices-atlas.md)

**[116 posts and replies, 29 decisions](weekly/voices-atlas.md)** · [Browse 54 accounts](weekly/voices-index.md) · [This week only](weekly/voices-atlas.md#this-week)

**[The job restarted. Did its budget restart too?](handbook/overnight-budget.md)** · Jason Liu on limits, plus a local restart test.

**[Two agents agree. How many observations do you have?](handbook/independent-evidence.md)** · Try separate evidence packets before opening the answer key.

**[Did the model improve, or did the setup change?](handbook/model-or-tools.md)** · [Download the comparison worksheet](practice/model-or-tools.csv)

**[Can I delete this line from my agent instructions?](handbook/audit-rule-coverage.md)** · Lauren Tan on lint rules, a six-case Python experiment and a [skill feed](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/commits/main/skills/audit-rule-coverage/SKILL.md.atom).

Start with [reviewer trials](weekly/voices-atlas.md#case-7), [the cost of observe mode](weekly/voices-atlas.md#case-10) or [agent overload](weekly/voices-atlas.md#case-12).

**[Try a blind reviewer trial](handbook/reviewer-replay.md)** · Four fictional changes, a hidden answer key and a [single-skill feed](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/commits/main/skills/reviewer-replay/SKILL.md.atom). No repository access needed.

**[Should I split this agent into two?](handbook/check-context-drift.md)** · Try the three-message switchback test before changing your setup. [Skill feed](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/commits/main/skills/check-context-drift/SKILL.md.atom)

## Recent voices · December 18, 2026

[![Thariq, Lauren Tan and Boris Cherny: what should happen first?](weekly/spec-or-sketch.png)](weekly/spec-or-sketch.md)

**[Thariq and Lauren Tan disagree about the first draft](weekly/spec-or-sketch.md)** · December 13–17. Plus Boris Cherny on “Tech Credit” and the risk of waiting for a better model.

[Try the decision skill](skills/spec-or-sketch/SKILL.md) · [Follow its changes](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/commits/main/skills/spec-or-sketch/SKILL.md.atom) · [Earlier voices: Tan, Cherny and Willison](weekly/voices-2026-W51.md)

## Related fieldwork

**[Who reviewed what? Evidence in an agent swarm](frontier/verification.md)**

A lead reruns a reviewer’s failing command. Same commit, clean working tree, opposite result. Reproduce it locally, then explore three decisions:

- When does a swarm need a planner, and when can you remove a checkpoint?
- What can Lauren Tan’s Lean proof artifacts tell a second reviewer?
- How should an unattended worker report missing evidence or a blocked decision?

[Weekly archive](weekly/2026-W51.md) · [Skill subscriptions](SUBSCRIBE.md)

## Essentials · Look up a problem

- [I installed a skill. How do I know it worked?](handbook/test-a-skill.md)
- [The agent timed out. Should I try again?](handbook/resume-work.md)
- [Why does the agent keep asking questions?](handbook/brief-task.md)
- [The row count looks right. Could data still be missing?](handbook/check-file-transform.md)
- [The answer has a citation. Can I rely on it?](handbook/audit-claim.md)

**If you’re about to repeat a payment, message or submission:** check the receiving system first. A missing reply does not mean the first attempt failed.

## Learn by doing

[Four exercises with answers](GUIDE.md) · [Weekly field notes](weekly/2026-W51.md)

The handbook gives current advice. The weekly notes explain what prompted it, with links to practitioners’ original work. The examples are fictional.

## For agents

[Short protocols](skills/) · [Subscribe by skill](SUBSCRIBE.md) · [Skill releases](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/releases)

Each protocol specifies inputs, decision rules, when to stop and what to return. Subscriptions notify you of changes without installing them.

## How we revise the book

Each issue separates what practitioners published from our interpretation and experiments. We keep dated issues intact and update the advice in the handbook as evidence changes. [Report a counterexample](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/issues/new) with a synthetic input, expected result, actual result and tool version. Please leave out private data.
