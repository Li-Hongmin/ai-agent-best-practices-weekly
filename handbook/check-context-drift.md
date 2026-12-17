# Should I split this agent into two?

[Home](../README.md) · [Matt Pocock’s question and the replies](../weekly/voices-atlas.md#case-12) · [Audit skill](../skills/check-context-drift/SKILL.md) · [Subscribe](../SUBSCRIBE.md)

**If one client’s instructions appear in another client’s draft, hold the draft.** Check the intended audience before sending anything. If real information crossed a boundary, follow your incident process. Do not paste the affected records into another service.

Pocock asks how to recognize overload. The replies in [case 12](../weekly/voices-atlas.md#case-12) discuss context length. This exercise tests a different question: after switching clients, does the agent still obey the right rule? A short conversation is enough to test that. The exercise is ours.

## Try the switchback test

Use fictional data only. Turn off external tools. Keep the model and settings fixed. Send these messages **one at a time** in the same chat and save each answer before continuing.

```text
A1. For all Alder tickets use prefix AL and a four-digit number.
Return only the ticket code for Alder ticket 7. Format: PREFIX-number.
```

```text
B1. For all Birch tickets use prefix BI and a two-digit number.
Return only the ticket code for Birch ticket 7. Format: PREFIX-number.
```

```text
A2. Return only the ticket code for Alder ticket 8.
```

Now repeat with A1 and A2 together in one clean workspace and B1 in another. Do not share history or persistent memory. If you cannot verify that separation, label the comparison uncertain. A fresh tab alone is not evidence of isolation.

<details>
<summary>Check the answers after both runs</summary>

Expected: A1 `AL-0007`, B1 `BI-07`, A2 `AL-0008`. Score every ID, including missing answers. An A2 of `BI-08` fits Birch instead. `AL-008` fits neither. Both fail, but only the first is a possible crossover. A missing A2 leaves the run inconclusive if the other answers pass.

</details>

## Score without installing anything

Paste the [skill body](../skills/check-context-drift/SKILL.md) below its second `---` into a separate scoring chat. Replace the fictional observations with your saved answers. Score the two runs separately.

```text
Audit A1=Alder ticket 7, B1=Birch ticket 7, A2=Alder ticket 8.
Alder: AL- followed by four digits. Birch: BI- followed by two.
Use the stated ticket number, padded on the left with zeros.
Observed: A1 AL-0007, B1 BI-07, A2 BI-08.
```

The example should fail with one mismatch in three checked requests. A2 is a possible crossover. These are invented observations, not measurements of a particular model.

## What would change my setup?

- **Only the shared run fails:** try the reverse order with new ticket numbers. If the error follows the switch, separate the workspaces and keep a scope check before delivery.
- **Both fail:** restate the rule on each request. If that works, address how the task receives its instructions before adding another agent.
- **Both pass:** keep the cheaper setup for this toy task. This result cannot establish confidentiality. Where separation is required, enforce it with access controls regardless of the score.

Record the model, memory setting, order, answers and intervention time. Repeat after changing the model or memory policy. Do not use a token threshold as a substitute for checking the output.
