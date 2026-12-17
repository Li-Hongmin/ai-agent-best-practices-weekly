# Lauren Tan, Boris Cherny and Simon Willison in their own words

December 18, 2026 · [Home](../README.md) · Selected remarks from December 9–16. The first two come from the previous week.

![Tan on language constraints, Cherny on spoken delegation and Willison on configuring a run](voices-2026-W51.png)

## Lauren Tan (@poteto) · December 9

> “the language you choose is a form of agent harness”[1]

Tan was asking whether a new framing of the software engineer’s job resonated with readers. She connected it to her decision to create a programming language.[1]

**Our reading.** A team can put a rule in a prompt or make it impossible to express a particular invalid state. For example, a function that accepts only a `ReviewedDraft` makes the review step visible in its interface. That example is ours. Tan’s post doesn’t establish that any one language produces better agents.

## Boris Cherny (@bcherny) · December 10

> “I talk through my to-do list with Duet on walks”[2]

Cherny says that by the time he returns, Claude can have a working pull request or code already landed. He describes starting or checking a coding session from the same conversation.[2]

**Our reading.** The interesting detail is the continuity of the conversation. He can hand off a task and later check the same run without reconstructing the brief. This is a personal account, not a typical completion time or a recommendation to merge unattended.

## Simon Willison · December 16

> “your agent can now suggest and configure enrichments”[3]

Willison finishes that thought with “for you to run against your data.” He is describing a specific Datasette feature for applying transformations across rows, such as geocoding.[3]

**Our reading.** A configured operation can itself be the deliverable. If the agent proposes a transformation for a million records, you can inspect the operation before deciding whether to run it. This is not a claim about default permission enforcement.

## Read them together

Cherny describes coming back to finished work. Willison describes coming back to a choice. Tan raises a question upstream of both: what can the agent express in the first place? That contrast is editorial. The three were not debating one another.

**Source note.** Tan’s post was visible in a reply thread. Cherny’s excerpt was checked against indexed text of his post; direct retrieval of the post was unavailable. Willison’s excerpt comes from his signed blog entry. The dates refer to the remarks, not the date this issue was assembled.

## Sources

[1] https://x.com/poteto/status/2130810986537885779
[2] https://x.com/bcherny/status/2131105499487887415
[3] https://simonwillison.net/2026/Dec/16/datasette-enrichments
