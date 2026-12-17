# AI Agent Best Practices Weekly

A living field guide for people who delegate work to AI agents and still have to answer for the result.

**[Read the field guide](GUIDE.md)** · **[Subscribe by skill](SUBSCRIBE.md)**

**Start here:** [Try the three-row test](weekly/2026-W51.md) · [Get the review skill](skills/check-file-transform/SKILL.md) · [Subscribe to releases](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/releases.atom)

## Choose a task

- [Turn a vague request into a testable brief](skills/brief-task/SKILL.md)
- [Check a file transformation](skills/check-file-transform/SKILL.md)
- [Audit a claim against its source](skills/audit-claim/SKILL.md)
- [Resume interrupted work without repeating it](skills/resume-work/SKILL.md)

## What to try today

Before you delegate a file conversion, write down one pair of records that must stay distinct. Give the agent a read-only copy and a separate output folder. Check the result against your example before you use it.

Copy this into a fresh review session:

> Compare the original sample and the proposed output without changing either. State which rows the rule allows you to drop. Show the first unexpected change, or say exactly what you checked. If the rule is ambiguous, give me one example where the choice matters.

**Why a fresh review?** You want the reviewer to derive the expected result from the task, without seeing the first agent’s explanation. Keep the reviewer's access read-only.

## Weekly editions

- [2026-W51 · What does “don’t touch the original” actually protect?](weekly/2026-W51.md) — Simon Willison, Lauren Tan (@poteto) and Mitchell Hashimoto. Includes sample data, expected output and a prompt comparison you can run yourself.

## Subscribe to the skills

[Import all four feeds or follow one skill](SUBSCRIBE.md). For tagged editions, choose **Watch → Custom → Releases** on GitHub or add the [release feed](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/releases.atom) to your feed reader. Each release lists the skills that changed. Notifications never change your agent's configuration.

1. Open [check-file-transform](skills/check-file-transform/SKILL.md). To try it without installing anything, paste the instructions below the metadata into a new chat with the fictional example from Issue 01.
2. If your agent supports `SKILL.md`, copy the reviewed `check-file-transform` folder into its project skills directory. Keep your previous version outside that directory.
3. On a new release, compare the instructions with your copy. Repeat the smoke test before replacing it. To roll back, restore the previous folder. Unwatch releases to stop notifications.

## How we revise the book

Each issue separates what practitioners published from our interpretation and experiments. We keep dated issues intact and update the advice on this page as evidence changes. [Report a counterexample](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/issues/new) with a synthetic input, expected result, actual result and tool version. Please leave out private data.
