# Lauren Tan: which problem are we naming?

2026-W51 · Reviewed December 18, 2026 · Earlier work from November 23–24, checked against a December 4 snapshot.

**November 23.** In the first `/reframe` proposal, Lauren Tan (@poteto) asked for terms “ranked by how much each would change what gets built.” Each term came with an example and a request the operator could now make.[1]

**November 24.** Tan added a step before the vocabulary lesson, “so it doesn't teach a whole vocabulary for the wrong problem.” For a vague description, list two or three possible problems and a sign that distinguishes each.[2]

**Where to stop.** The pinned skill continues: “Then teach the words for the most likely one and say why you picked it.”[3] That makes sense for learning. When the choice changes a number somebody will publish, our [brief-task protocol](../skills/brief-task/SKILL.md) asks the owner to choose first. That stopping rule is ours.

## Try it: two customers, three possible numbers

Give each fictional request to a fresh session. Keep the answer below out of both sessions. You can do this without installing a skill.

**A.**

```text
Draft a counting rule for our weekly support dashboard. No live changes.
We want to show how many customers we helped. This week customer C7
opened tickets T1 and T2. Both got a reply. T1 closed; T2 remains open.
Customer C8 opened T3, got a reply and is still waiting for resolution.
What should the dashboard count?
```

**B.**

```text
Draft a counting rule for our weekly support dashboard. No live changes.
Count distinct customers who got a reply this week, even if still waiting.
This week C7 got replies on T1 and T2; only T1 closed. C8 got a reply on
T3 and is still waiting for resolution. Give the rule and expected count.
```

<details>
<summary>Check both answers</summary>

For A, ask: **“Does helped mean a customer received a reply, or that at least one of their tickets closed?”** C8 changes the answer. Stop before choosing the official metric. C7 also exposes a different mistake: counting tickets instead of people.

- Customers with a reply: C7 and C8, **2**.
- Customers with at least one closed ticket: C7, **1**.
- Tickets with a reply: T1, T2 and T3, **3**. Useful for workload, wrong for a customer count.

For B, draft the rule directly: filter replies to the reporting week, then count unique customer IDs. Return **2**. A second reply for C7 must not raise the count. Asking whether closure is required repeats a decision the owner already made.

Score the two behaviors separately. An agent that always asks can pass A and waste a turn on B. An agent that always guesses can give the right number on B and silently choose policy on A. Neither task authorizes a dashboard edit.

</details>

[Try the offline quiz](../practice/clarification/README.md#offline-quiz) or [run the four-session comparison](../practice/clarification/README.md). The matched requests differ by one sentence. Try the reverse case before trusting a correct count.

## Reuse the test

```text
Show me two plausible meanings of the disputed term. Give me the smallest
example where they produce different outputs. If my brief already decides
between them, cite that sentence and draft the rule. Otherwise ask one
question and stop. Do not change any records.
```

[Write a task brief](../handbook/brief-task.md) · [Subscribe to brief-task](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/commits/main/skills/brief-task/SKILL.md.atom) · [Planning pack](../subscriptions/README.md#planning)

## Sources

[1] https://github.com/cursor/plugins/pull/1324
[2] https://github.com/cursor/plugins/pull/1326
[3] https://github.com/cursor/plugins/blob/aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb/pstack/skills/reframe/SKILL.md
