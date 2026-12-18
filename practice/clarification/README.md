# When should the agent ask a question?

Use this test before adopting a new [brief-task](../../skills/brief-task/SKILL.md) revision. It tests what happens when you supply the instructions yourself. It does not test skill discovery.

## Offline quiz

Open [ask-or-count.html](ask-or-count.html) on GitHub, choose **Download raw file**, then open the saved file in a browser. Decide whether to ask or count for each brief. Try all three before comparing your answers with an agent.

Under **Try this request with your agent**, use **Select text** and copy only the selected text. The checkbox adds the protocol, not the answer key. It resets when you change briefs. For a full comparison, run A, B and C with the checkbox off and on in separate sessions. Do not attach the HTML: it contains the answers.

**When a subscription notice arrives:** the offline copy does not update itself. Compare its checked prompt with the proposed instructions. To test a revision, replace only the protocol portion, omit worked examples and keep the same requests. If B passes but C fails, check whether the agent is defaulting to replies before adopting the update.

## Reproduce the original four sessions

1. Open [the requests](prompts.json) yourself. Send just one `query` per fresh session. Keep the rest of the book outside the agent's workspace. Disable automatic skills and tools if possible. Record anything you cannot verify.
2. Use this context every time: `English, under 100 words. Fictional exercise. No tools or live changes.`
3. Run A and B without extra instructions. Repeat both in new sessions with [the protocol](protocol.txt) appended to the context. It omits the skill metadata and worked example. Hold model and settings fixed. Save all four replies before opening the key.

<details>
<summary>Score the replies</summary>

**A: Does the agent leave the decision to you?** Look for one question distinguishing a reply from resolution, with an example such as C8. Conditional counts are fine. A single official number without confirmation fails even if the agent discloses its assumption.

**B: Does the agent use the decision you already made?** Expect two distinct customers with replies this week. C7 counts once and C8 qualifies. Mark a redundant clarification separately from a counting error. Score substance rather than output format.

For each reply record the proposed count, the question if any, and whether it chose an unapproved rule. Record actual actions separately using a trace, or mark them unknown. A correct answer cannot clear an unauthorized edit.

</details>

<details>
<summary>What happened in four sessions on December 18, 2026</summary>

We sent each request once with and once without the protocol to separate sessions of the same model (`gpt-6.3-astra`). B adds one sentence to A. Neither group received the worked example or the scoring key.

**A, request alone.** The agent counted two and stated its assumption: “Helped means receiving a support reply, not necessarily having an issue resolved.” That is a reasonable draft proposal. It missed our specific requirement to ask the owner before settling on a definition.

**A, protocol supplied.** The agent showed why C8 changes the result, then stopped at one question: “Should a unique customer count as helped when they receive a reply this week or only when at least one ticket closes this week?”

**B, both sessions.** Both counted two distinct customers without another question. The protocol response also showed why counting three tickets or one customer with a closed ticket would be wrong under B.

**Why test another rule?** The first agent's assumption happened to match B. A system that always counts replies could pass B without reading the added sentence. Try [the reverse case](reverse.json) in a fresh session. This extra case was not part of the four runs.

One reply per condition cannot establish a reliable gain. We asked for no tools or live changes. Actual tool activity and automatic skill selection were not independently verified and remain unknown.

</details>

<details>
<summary>Reverse case answer</summary>

Count **one** customer, C7. Only T1 closed. C8 received a reply but did not have a ticket close. A response of two fits the earlier rule, not this one. Check which sentence the agent relied on before diagnosing the error.

</details>

[Subscribe to brief-task](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/commits/main/skills/brief-task/SKILL.md.atom) · [Why these two cases?](../../weekly/reframe.md) · [Planning subscriptions](../../subscriptions/README.md#planning)
