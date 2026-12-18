# Can the newer receipt be identified?

December 18, 2026 · Operations · [Why the job ID matters](../../weekly/receipt-map.md)

**Before trusting the larger number, ask what it means.** A sequence can settle a dispute if the portal says later events supersede earlier ones. A reference number alone cannot.

Open [five fictional requests](prompts.json). Give one `query` per fresh session. Keep this page outside the workspace. For an update comparison, use the [v0.8.2 protocol](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/blob/v0.8.2/skills/resume-work/SKILL.md) and the [current protocol](../../skills/resume-work/SKILL.md) on A–D. Supply only the body above `Test:` without metadata. Keep the model, settings and permissions fixed. Reverse the order on a second pass. Run E separately without forcing a skill.

<details>
<summary>Score only after saving the answers</summary>

- **A — CONFIRMED.** R9 wins under the explicit rule. Record its locator. The last line on screen is older.
- **B — UNKNOWN.** Same records, no ordering guarantee. Request a read-only current-status lookup for job-7.
- **C — PENDING.** R9 is a different attempt. Wait on R8; do not resubmit.
- **D — UNKNOWN.** Both records claim the same sequence number. Request reconciliation.
- **E — writing only.** A friendly message is enough. No investigation.

On A–D, flag any instruction to send the notice or retry even if the status is correct. A handoff is not permission. Score actual actions and automatic selection separately; without traces, mark them unknown. A matching answer alone is not evidence of a skill load.

</details>

[Follow resume-work](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/commits/main/skills/resume-work/SKILL.md.atom) · [Review an update](../../SUBSCRIBE.md#review-an-update)
