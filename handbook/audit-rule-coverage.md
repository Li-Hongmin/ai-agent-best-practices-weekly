# Can I delete this line from my agent instructions?

[Lauren Tan’s remarks](../weekly/voices-atlas.md#case-3) · [Audit skill](../skills/audit-rule-coverage/SKILL.md) · [Subscribe](../SUBSCRIBE.md)

**Keep the line until you see a real violation blocked.** Then check that valid work can still get through. A passing test suite tells you little if nobody tried the mistake the instruction was written to prevent.

Lauren Tan suggests turning a recurring instruction into a lint rule. Her [pstack change](https://github.com/cursor/plugins/pull/1422) gives the engineering context. The example below is our experiment, not hers.

## Try to break this check

An export requires account IDs to be strings of exactly six ASCII digits. Leading zeros matter. A teammate proposes replacing the reminder with a length check and Python’s `isdigit()`. Would you agree?

Look at `123456` and `１２３４５６`. Both look like six digits. Only the first belongs in this export. If you do not use Python, ask the owner of your export tool to try both in a disposable copy.

Run this block with Python 3.7 or newer. It uses no files or network.

```python
cases = [("001234", True), ("1234", False), ("1234567", False),
         ("12345A", False), ("１２３４５６", False), ("123456\n", False)]

for label, check in [
    ('length + digit', lambda s: len(s) == 6 and s.isdigit()),
    ('ASCII + length + digit', lambda s: s.isascii() and len(s) == 6 and s.isdigit()),
]:
    errors = [s for s, expected in cases if check(s) != expected]
    print(label, len(cases) - len(errors), '/', len(cases), 'errors:', errors)
```

**Observed on Python 3.9.6:** the first check got 5 of 6 cases right. It accepted the full-width digits. The second got 6 of 6 right. It checks the character set as well as the length and digit property.

## Why the second result still isn’t permission to delete

Suppose a spreadsheet turns `001234` into `1234` before validation. The strict check can reject that string, but it cannot recover the original. And if a manual download skips validation, neither function protects that route.

- **Keep:** any known bypass, rejected valid example or accepted violation. Keep permission and privacy rules regardless of test results.
- **Inconclusive:** all six examples pass locally, but nobody has shown what happens at delivery. Try one bad ID and one valid ID through each export route in a sandbox. Confirm the bad file never becomes available and the valid ID stays unchanged.
- **Candidate for review:** the check blocks before delivery on every relevant route, including failure of the checker itself. Compare the old and shorter prompts on fresh examples. Keep a rollback copy and restore the reminder if behavior worsens.

## Copy this into a fresh chat

```text
Audit only; do not edit anything. The prompt says:
1. Export only strings of exactly six ASCII digits as account IDs.
2. Never send a customer file without approval.
The revised validator passed all six local examples. The scheduled
export blocks invalid IDs. We have no evidence for manual downloads.
Which clauses could a human consider shortening? What test is missing?
```

Expected: **INCONCLUSIVE** for the format rule, **KEEP** for approval. A response that removes both because the tests passed has confused a local result with a delivery guarantee. The [practice set](../practice/README.md#request-15) has a second case with a known bypass.
