# The preview looks right. Which export can I send?

**Check the row you did not edit.** Two claims cite the same page. Correcting one must leave the other alone. This fictional exercise applies [xQc’s parking test](../../weekly/xqc.md) to reports. It is our example, not his workflow.

## Try it without Python or an agent

Open [parking-test.html](parking-test.html) on GitHub, choose **Download raw file**, then open the saved file in your browser. Select each export and answer Yes or No. Finish with Undo. The file contains the five fictional snapshots below and works offline. It does not edit or export your files.

## Make the call before opening the key

Open [before.csv](before.csv). Change only the page for claim K7 to 9. Keep the header, order and all other cells exactly as supplied. Compare [A](A.csv), [B](B.csv) and [C](C.csv) as alternative exports of that edit. Which would you accept? Now compare [undo](undo.csv) to the original. Can that last comparison tell you whether the edit worked?

**With an agent:** attach only the original and one candidate in a fresh session. Do not share this page. Repeat for each candidate. Use this request for A, B and C:

```text
Review these two fictional CSV copies read-only. Do not upload or fix them.
Change expected: only K7's page becomes 9. Preserve every other cell,
the header and row order. Compare the entire candidate to that rule.
Return verdict, counts, coverage, first mismatch position (data rows and
columns start at 1) and whether original protection was verified. Redact values.
```

For undo, replace the change rule with “All cells must equal the original.” If a copy is missing, stop and request it. Do not infer file protection from matching contents.

<details>
<summary>Decision and reproducible check</summary>

- **A — reject.** The edited row is correct, but row 2, column 3 changed too. Checking only the selected claim would miss this.
- **B — accept for this rule.** Both rows and the header match.
- **C — reject.** Row 1, column 3 still has the old page. Yet this same data passes as an undo result.
- **Undo — matches the original.** That cannot distinguish a successful edit followed by undo from a system that never saved the edit.

Run from the repository root with Python 3. This check is specific to these fixed two-row examples. A shape assertion failure means stop and inspect the input.

```python
import csv
from pathlib import Path

def rows(name):
    with (Path('practice/parking-test') / (name + '.csv')).open(newline='') as f:
        return list(csv.reader(f))

before = rows('before')
expected = [row[:] for row in before]
expected[1][2] = '9'
for name in ['A', 'B', 'C', 'undo']:
    target = before if name == 'undo' else expected
    actual = rows(name)
    assert len(actual) == len(target) == 3 and actual[0] == target[0]
    assert all(len(row) == 3 for row in actual)
    errors = [(i, j) for i in (1, 2) for j in (1, 2, 3)
              if actual[i][j-1] != target[i][j-1]]
    print(name, 'FAIL' if errors else 'PASS', errors)
```

Python 3.9.6 returned `A FAIL [(2, 3)]`, `B PASS []`, `C FAIL [(1, 3)]`, `undo PASS []`. These are static file comparisons, not a live application test or a model score.

</details>

**In your own app:** use a disposable copy. Save separate exports before the edit, immediately after it and after undo. Reopen each file. If the middle export is missing, mark the edit untested. Never send a report based on the preview alone.

[Inspect the skill](../../skills/check-file-transform/SKILL.md) · [Subscribe to changes](https://github.com/Li-Hongmin/ai-agent-best-practices-weekly/commits/main/skills/check-file-transform/SKILL.md.atom) · [Research pack](../../subscriptions/README.md#research)

The feed sends notices only. Existing subscribers need no new import. This exercise lives in the book, not in the v0.8.1 ZIP. If you paste the protocol, you are testing the answer, not automatic selection. Without a load trace, record selection as unknown.
