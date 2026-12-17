# The row count looks right. Could data still be missing?

**Yes. Keep the original and compare the records before using the new file.** A duplicate can replace a missing entry without changing the total.

## Try this before opening a spreadsheet

Open a fictional sample in a plain text viewer. The original IDs are `0017`, `17`, `0017`. The instruction is to keep the first copy of each distinct ID. Which result would you accept?

- `0017`, `17` keeps both IDs.
- `17`, `17` has the right number of rows but drops the first ID.
- `17`, `0017` keeps both IDs but changes their order. Reject it if the task requires the original order.

If the zeros appear in the text file but disappear on screen, check the viewer’s import settings before changing the file. If the zeros are missing from the file itself, start again from the untouched input. Padding every ID to four digits would corrupt the valid ID `17`.

## When a spot check is enough

A sample can help you decide whether a draft is worth pursuing. It cannot certify every record. Before using a file for payments, grades or eligibility, have the data owner reconcile the full set against the agreed rule. If the original is missing, stop and locate a trusted backup.

## Ask for a useful review

> Compare the files as text. Report the first mismatch by row and column without revealing personal values. Tell me how much of the file you checked. Do not repair it.

[Try the complete example](../weekly/2026-W51.md). If the definition of a duplicate is unclear, [settle the rule first](brief-task.md).

[Handbook](../README.md) · [Practice cases](../GUIDE.md) · [Agent protocol](../skills/check-file-transform/SKILL.md)
