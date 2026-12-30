---
name: model-assumptions-log
description: Creates and keeps an assumptions register for a financial model, so every key input has a plain description, unit, value, source, date, owner, confidence level and sensitivity note, and every change is recorded with who made it and why. Use when someone asks "document my model assumptions", "assumptions sheet template", "where did this number come from", "audit trail for the forecast", "change log for a financial model", "handover notes for a model", or before sending a model to investors, lenders or a new owner.
license: MIT
---

# Financial Model Assumptions Log and Change Log

Six months after a model is built, nobody remembers why churn was 3% or where the rent figure came from. A reader who cannot trace an input will either distrust the whole model or, worse, trust a number nobody can defend. An assumptions log fixes both, and it makes updating the model much faster.

## What to record for each input

Keep the log next to the inputs, ideally on the same sheet, one row per key assumption.

| Field | What goes in it |
| --- | --- |
| ID | Short code used in notes and the change log, such as REV-03 |
| Description | Plain words: "Monthly churn of paying customers" |
| Value and unit | The live value, linked to the input cell, with its unit |
| Basis | How the value was set: history average, contract, quote, management target, agent placeholder |
| Source | Document, report or person, with enough detail to find it again |
| As of | Date the source was current |
| Owner | Person who answers for the number and updates it |
| Confidence | High, medium or low, with one line on why |
| Sensitivity | How much a reasonable change moves the key output, from the sensitivity work |
| Review | When it should next be checked, or the event that triggers a check |

Link the value column to the input cell, not the other way round. The input cell stays the single source of truth; the log just reads it, so it never drifts.

## Grading the basis honestly

Not all sources are equal. Writing the basis down stops a hope from being read as a fact.

- **Contracted**: a signed contract, a loan agreement, a lease. Strongest.
- **Observed**: computed from the company's own history. Strong, if the future resembles the past.
- **Quoted**: a supplier or adviser quote, or a published rate from an official body. Note the date; quotes expire.
- **Benchmarked**: an external comparison. Note how comparable it really is.
- **Target**: what management plans or hopes. Label it as a target. Readers deserve to know.
- **Placeholder**: set by the agent or analyst only to make the model run. Must be replaced or confirmed by the user before the model is used.

Any placeholder still in the log when the model is shared is a problem. Show a count of placeholders on the checks sheet.

## Regulated and changing numbers

Tax rates, payroll charges, minimum wages, interest base rates, exchange rates and similar values change over time and differ by country. For each:

- Record the official source and the date it was read.
- Ask the user which country and which rules apply.
- Set a review date. Many of these change at a fiscal year start or on a published date.

Never fill such a value from memory, even as a placeholder, without labelling it clearly and telling the user to confirm it with the official source or their adviser.

## The change log

On the cover sheet or the log sheet, one row per change:

```text
Date | Version | ID changed | Old value | New value | Changed by | Reason | Approved by
```

Rules that keep it useful:

- Every change to a key input gets a row, even small ones.
- The reason says why, not what: "Q3 actual churn came in higher", not "updated churn".
- When outputs that people have already seen change, note the size of the change in the key output.

## Building a log for an existing model

1. List every input cell. If inputs are scattered, this is also the moment to note where they are; propose moving them only with the user's agreement.
2. For each input, ask the user or the model owner the basis and source. Record "unknown" where nobody knows; that is useful information.
3. Rank inputs by sensitivity and spend most effort sourcing the top ten.
4. Mark anything the agent inferred as a placeholder.
5. Share the log with the user for review before it is treated as final.

## Handover

When a model changes hands, the log plus a short note is the handover pack. The note covers how to roll the model forward a period, which inputs need updating each month or quarter, the known weak spots, and the open questions. Ask the user who the new owner is and whether any sensitive inputs, such as salaries, should be removed or aggregated before the file is passed on.
