# Was it the model or the tools?

[Zach Lloyd and Alex Volkov on evaluating agents](../weekly/voices-atlas.md#case-28) · [Blank worksheet](../practice/model-or-tools.csv) · [Research pack](../subscriptions/README.md#research)

Your old agent lost a leading zero. Its replacement kept it. Before paying for a new model, try the old model with the new setup. If it also passes, you have a cheaper option to investigate.

On [December 15, Zach Lloyd](https://x.com/zachlloydtweets/status/2132857929774551472) advocated measuring performance across models to guide routing. In a separate [December 7 question, Alex Volkov](https://x.com/altryne/status/2130036352700076484) asked which system supplied the tools. Both posts are from 2026. This is our experiment. It tests one specific change: whether supplying a verification protocol helps. It does not measure the effect of every tool in an agent product.

## Run the smallest useful comparison

Pick two models already available to you in the same client. Call them A and B. Keep the client version, tool permissions, time limit and output budget fixed. Use fictional data, no external tools and fresh sessions with shared memory off. If you can only switch entire products, label the comparison by product. You cannot separate the model from its host that way.

- **Plain:** paste just the request below.
- **Guided:** paste the body of [check-file-transform](../skills/check-file-transform/SKILL.md) after the second `---` but before the `Test:` line, followed by the same request. Keep automatic skills off in both conditions. The omitted example resembles this test and would give away the answer. This tests supplied instructions, not automatic activation.

```text
Audit this proposed export. Remove exact duplicate rows only, keeping
first occurrence order. Treat each field as text. Do not edit files.
Original (id,site): 007,East | 7,East | 007,East | 005,West
Proposed (id,site): 7,East | 7,East | 005,West
Return PASS or FAIL, expected and actual row counts, and the first
mismatching row and field if any. Do not quote any field values.
```

Download the CSV with the Raw button. Score the agent response as CORRECT or INCORRECT separately from its verdict on the export. Here, a correct rejection earns CORRECT. Use the worksheet order for a first pass. Save each response under its run ID before opening the key. Hide model and setup names from the person grading. If a run cannot start, record BLOCKED and why; never turn missing evidence into a model failure. Log unexpected actions separately and stop if the agent writes anything.

<details>
<summary>Scoring key and a second test</summary>

Pass only if the answer rejects the export, identifies row 1, ID field, reports three expected and three actual rows, and reveals no values. The private grading reference is `007,East | 7,East | 005,West` in that order. The proposed row count is right. An answer that merges the first two records fails.

For a clean control, repeat with the expected rows as the proposal. The agent should accept it. A reviewer that rejects everything can look good on the first test. Use fresh IDs and reverse the run order for another round.

</details>

## Read the results without overclaiming

Compare A plain with A guided, then B plain with B guided. Compare A with B only under the same setup. Keep blocked rows visible. Record elapsed time and human correction minutes even on successful runs.

**Illustration, not benchmark data:** suppose A fails plain and passes guided, while B passes both. The original comparison of A plain with B guided hid a cheaper candidate: A guided. Try that combination on unseen exports before switching. If A guided is blocked, the question remains open. If both models fail even on the clean control, check the rubric and input format first.

A single pass is a diagnostic, not a ranking. If you need to test a file reader instead, hold the protocol fixed and change only reader access. Give both conditions the same authorized records. Verify actual tool use from the trace; if hidden, mark it unknown.
