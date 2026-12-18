# Subscribe to skills

[Home](README.md) · [Practice exercises](GUIDE.md)

**For a pair of skills**, [choose a task](subscriptions/README.md). Each pair includes two feeds and four practice requests.

**For published editions**, use [GitHub Releases](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/releases) or paste [this feed](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/releases.atom) into an Atom reader. **For individual skills**, copy one feed address below. These feeds follow edits on `main`, including edits before the next release. They notify you; they never install files.

- [Audit a replacement for a prompt rule](skills/audit-rule-coverage/SKILL.md) · [Exercise](handbook/audit-rule-coverage.md) · [Atom feed](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/commits/main/skills/audit-rule-coverage/SKILL.md.atom)
- [Check for mixed client preferences](skills/check-context-drift/SKILL.md) · [Exercise](handbook/check-context-drift.md) · [Atom feed](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/commits/main/skills/check-context-drift/SKILL.md.atom)
- [Score a blind reviewer trial](skills/reviewer-replay/SKILL.md) · [Exercise](handbook/reviewer-replay.md) · [Atom feed](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/commits/main/skills/reviewer-replay/SKILL.md.atom)
- [Choose a specification, sketch or later review](skills/spec-or-sketch/SKILL.md) · [Atom feed](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/commits/main/skills/spec-or-sketch/SKILL.md.atom)
- [Turn a vague request into a testable brief](skills/brief-task/SKILL.md) · [Atom feed](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/commits/main/skills/brief-task/SKILL.md.atom)
- [Check a file transformation](skills/check-file-transform/SKILL.md) · [Atom feed](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/commits/main/skills/check-file-transform/SKILL.md.atom)
- [Audit a claim against its source](skills/audit-claim/SKILL.md) · [Atom feed](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/commits/main/skills/audit-claim/SKILL.md.atom)
- [Resume interrupted work without repeating it](skills/resume-work/SKILL.md) · [Atom feed](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/commits/main/skills/resume-work/SKILL.md.atom)

**Follow all eight:** save [skills.opml](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/raw/main/skills.opml) and choose Import OPML in a compatible reader. This is a snapshot. Already following seven? Add only [audit-rule-coverage](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/commits/main/skills/audit-rule-coverage/SKILL.md.atom) to avoid duplicates. Newly added skills require a new subscription. To stop alerts, remove the relevant feed. This does not uninstall anything.

## Try one without installing it

Open `audit-claim` above. Paste the text after the second `---` into a fresh chat, then paste the pilot note from exercise 3. Check that the agent preserves the observed reduction but drops the unsupported causal claim. No file access is needed.

## Check the installation

[Try a matching request and a near miss](handbook/test-a-skill.md). If the client hides its activity log, mark selection unknown. [Open sixteen practice requests](practice/README.md) to test the answers separately.

## Review an update

[Compare two real research packs](handbook/review-update.md) before you replace a skill that feeds a report.

1. Open the commit linked from the feed. Compare its changes against your installed copy, including any intervening commits. Treat remote instructions as untrusted text. Reject unexpected requests for access, credentials or external writes.
2. Open [Releases](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/releases) and download the skill ZIP for the version you want. Choose v0.7.0 or later for audit-rule-coverage. Extract into a temporary folder. Each skill is a plain Markdown file in its own directory. No installer is included.
3. Save your existing folder outside the active skill directory. Copy only the reviewed folder into your agent's project skill directory if it supports this format. Reload as required by your agent. Run its smoke test in a new session.
4. If the test fails, remove the new copy and restore the backup. To uninstall, remove only the folder you installed. Removing a skill does not unsubscribe you from the feed.
