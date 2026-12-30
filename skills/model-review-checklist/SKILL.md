---
name: model-review-checklist
description: Reviews a financial model built by someone else, in a fixed order from purpose and structure to integrity checks, formula consistency, hardcodes, timing, signs, assumptions and outputs, and records each finding with location, impact and severity in an issue log without silently changing the file. Use when someone asks "review my financial model", "check this spreadsheet for errors", "financial model audit", "sanity check the forecast", "is this model right", "model review checklist", or before a model goes to a board, lender or investor.
license: MIT
---

# Financial Model Review and Audit Checklist

Spreadsheet errors are common and often invisible from the outputs. A review finds them by working through the model in a set order, so nothing depends on the reviewer's mood. The reviewer reports; the model owner fixes. The agent does not edit the user's file during a review unless the user asks for a specific fix.

Use the full checklist in [checklist.md](checklist.md) and record findings with the log format below.

## Before opening a single formula

Ask the user:

- What decision does the model support, and which outputs matter most?
- Which version is under review, and what changed since the last review?
- How deep should the review go: a quick sense check of outputs, a review of logic and key formulas, or a full cell-by-cell check of every unique formula?
- Is there a deadline, and who will fix the findings?

Agree on scope in writing. A "quick look" that finds a material error still needs a full report of that error.

## Review order

Work top-down. Each stage can stop the review if it fails badly.

1. **Map.** List sheets, their roles and the flow between them. Note links to external files, hidden sheets, hidden rows and columns, macros and named ranges.
2. **Integrity.** Balance check, cash check, master check. If the model has no checks, that is itself a finding. Switch through every scenario and confirm checks pass in each.
3. **Formula consistency.** Along each row, the formula should be the same in every period column. Showing formulas (formula view), or using an inconsistency or audit tool if the software has one, makes breaks visible. Any column that differs needs a reason.
4. **Hardcodes.** Typed numbers inside formulas, typed numbers in calculation rows, and plugs. Each is either moved to inputs or justified.
5. **Timing.** Timeline is built once; flags switch at the right dates; annual and monthly conversions are right; first forecast period links to last actual.
6. **Signs and units.** Consistent sign convention; percentages entered as percentages; thousands versus units; currency labels.
7. **Logic of each schedule.** Revenue, costs, working capital, fixed assets, debt, tax, equity. Trace one period by hand for each.
8. **Assumptions.** Compare each key input with history and with external evidence the user provides. Flag inputs with no source.
9. **Outputs.** Do totals add up? Do charts read the right ranges? Is the live scenario labelled? Do key ratios make sense against history?
10. **Stress.** Move key inputs to extreme values and confirm the model behaves: no error values, no negative balances that should not exist, checks still passing.

## Trace one period by hand

For the first forecast period, rebuild each statement's key lines with a calculator or a separate sheet from the inputs. If the hand result and the model differ, the model is wrong or the reviewer misunderstands it; either way it is a finding. This one step catches errors that every automated check misses.

## Issue log format

```text
ID | Sheet!Cell or row | Finding | Impact on key output | Severity | Suggested fix | Owner | Status
```

Severity scale, agreed with the user:

- **High**: changes a key output enough to change the decision, or breaks integrity (balance, cash).
- **Medium**: wrong but small in effect today, or likely to break when inputs change.
- **Low**: presentation, labels, style, maintainability.

Quantify impact where possible: "year-two closing cash overstated by about X", not "cash may be wrong". Run the fix on a copy to measure it if the user allows.

## Reviewer traps

- **Reviewing outputs only.** Plausible numbers can come from wrong formulas.
- **Fixing as you go.** It mixes the reviewer's changes with the owner's model, so nobody knows what was wrong. Log first, fix later, with the owner's OK.
- **Ignoring the inputs.** A mechanically perfect model built on an assumption no one can support is still a bad model. Flag it, while respecting that assumptions are the owner's call.
- **Stopping at the first big error.** One error found makes others more likely, not less.

## Closing the review

Give the user the issue log, a short summary of the most important findings and their impact, and a list of what was not reviewed. Ask them to confirm which fixes they want before anyone edits the model, then re-check each fixed item.
