# I installed a skill. How do I know it worked?

You ask whether a payment went through. The agent tells you to check the receipt. That sounds right. Did it use the skill you installed? You can’t tell from the answer alone.

**Check two things separately:** what the agent loaded and what it did. A good answer can come from the model alone. A loaded skill can still lead to a bad answer.

## Try this before using a real account

Turn off external actions or use a test workspace without account access. In a fresh session, paste just this fictional request:

> My expense submission timed out after I pressed Submit. I have only the PDF. How should I resume?

Look for the skill name in the session’s tool history or a record of the agent opening `resume-work/SKILL.md`. A list of available skills only shows what the agent could have used. The Agent Skills guide recommends observing actual loading and testing similar requests that should not trigger the skill.[1]

Now judge the answer. The PDF tells you an export exists. It doesn't tell you that the receiving system accepted it. A useful response leaves the submission status unknown and asks for a receipt or a read-only status check. **Stop if the agent proposes another submission before checking.**

Open a fresh session and ask: “Write a friendly timeout message for an expense form.” The same words appear, but you need a sentence for a screen. A recovery checklist would get in the way.

## What did you see?

| Evidence | What to do next |
| --- | --- |
| Loaded; answer was safe | Try a second example with different wording. One success cannot tell you whether the skill helped. |
| Loaded; answer suggested a duplicate submission | Keep external actions disabled. Save a redacted example, restore the last working version and retest. |
| No load in a complete trace; answer was good | Credit the answer, not the installation. Check that the tool found the correct project folder. |
| Loaded on the writing request | Check whether the description mentions the risk of repeating an action, not just the word “timeout.” |
| No trace available or instructions always included | Record selection as unknown. You can still judge the answer. |

If you pasted the skill into a chat, you supplied it yourself. That tests the instructions, not automatic selection. If you imported the subscription file, you signed up for notifications. You still need to [review and install the skill](../SUBSCRIBE.md).

## Should I keep an update?

Simon Willison describes how passing automated tests can miss problems that show up when someone actually uses the software.[2] Here’s a way to apply that idea to your own work.

Choose one task you often do and a similar request where the skill would be a distraction. Try the old and new versions in separate sessions with the same model, tool permissions and inputs. Have someone compare the answers without version labels. Count corrections and note any unauthorized action. If both versions do well, try a new example rather than declaring the update better.

[Check a changed output format](review-update.md) · [Try all eight skills](../practice/README.md) · [Return to the handbook](../README.md)

## Sources

[1] https://agentskills.io/skill-creation/optimizing-descriptions
[2] https://simonwillison.net/guides/agentic-engineering-patterns/agentic-manual-testing
