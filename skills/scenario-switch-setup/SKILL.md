---
name: scenario-switch-setup
description: Adds named scenarios such as base, upside and downside to a financial model with one selector cell, a scenario input block, coherent cases built from linked driver changes, a live-case label on every output and a results table that compares cases without stale pasted values. Use when someone asks "add scenarios to my model", "scenario analysis in Excel", "best case worst case", "downside case for the bank", "scenario manager", "how do I switch between cases", or "what happens to cash if sales fall".
license: MIT
---

# Scenario Analysis Setup: Base, Upside and Downside Cases

Scenarios answer "what if the story is different", not "what if one number moves". A downside case is a coherent alternative future: sales slower, prices under pressure, customers paying later, hiring delayed. This skill wires such cases into a model so one cell switches all of them, and the outputs always say which case is showing.

## Design the cases with the user first

Before building, agree on a short description of each case in plain words. Ask the user what they fear and what they hope, and which drivers would move together.

```text
Case        Story                                              Drivers that change
Base        Plan as approved                                   none
Downside    Slower sign-ups, one key customer lost, later pay  new customers, churn, receivable days
Upside      Second product launches on time                    launch date, units, marketing spend
Stress      Lender's case or the user's "survive this" case    as the lender or user defines it
```

Three to five cases is usually enough. Each needs a reason a reader would accept. A "worst case" where every driver is at its worst at once is very unlikely and rarely useful for decisions; a plausible bad case is.

Ask whether a lender or investor has its own required case. If so, use their definitions exactly.

## Wire the switch

1. One selector cell on the inputs sheet, holding a case number or name, with data validation so only valid values can be typed.
2. A scenario block: each scenario driver on one row, one column per case, and a live column that picks the active value.

```text
Driver               Unit   Live   Base   Downside   Upside   Source / note
New customers / mo   #      =pick  80     60         95       sales plan v3
Monthly churn        %      =pick  3.0%   4.0%       2.5%     last 12 months avg
Receivable days      days   =pick  45     60         45       aged debtors report
Launch month         date   =pick  Jun    Sep        Apr      product roadmap

pick = INDEX(Base:Upside columns, case number)  or CHOOSE(case number, ...)
```

The numbers above are hypothetical layout examples. Every calculation in the model links to the live column only, never to a case column directly.

3. Show the live case name in the header of every output sheet and chart title, next to the master check. Printed pages without a case label get misread.

## What belongs in scenarios

- Put drivers in the scenario block, not results. A scenario that overrides revenue directly breaks the link between customers, cash and headcount.
- Keep the list short. Ten to twenty scenario drivers is typical; the rest stay as single inputs.
- Timing drivers (launch dates, hiring start dates, a loan drawdown date) are often more important than levels. Include them.
- Management responses belong in the case if they would really happen: a downside where the company keeps hiring at plan overstates the loss. Make the response its own driver so its effect is visible.

## Compare cases without stale values

A summary table that shows every case side by side is the most read page in the model. Options:

- **Data table on the selector cell.** A one-way data table with the case number as the input gives live results for each case. In the common spreadsheet programs the input cell must sit on the same sheet as the table, so the selector may need to live on the summary sheet. It recalculates with the model, so it stays current. It can slow large files; calculation set to "automatic except tables" helps, but then the user must recalculate before reading.
- **Macro that loops through cases and pastes values**, with a timestamp and the model version stamped next to the results. Mark the table as a snapshot.
- **Manual copy-paste** only for small models, and only with a date stamp.

Pasted values go stale as soon as an input changes. Any snapshot table must carry the date and version it was taken from.

## Reverse questions

Often more useful than a third case: what has to happen for something bad to occur?

- Breakeven: what level of new customers makes cash flow zero?
- Runway: in the downside, which month does cash fall below the minimum?
- Covenant: how far can EBITDA fall before the lender test fails?

Use goal seek or a simple search over the driver, and state the result as a threshold the user can watch in real life.

## Checks

- Switch to each case: the balance check and master check pass in all of them.
- Base case outputs match the version the user signed off before scenarios were added.
- No formula links to a case column directly. Search formulas for references to those columns.
- Probabilities: if the user wants to weight cases into one expected number, explain that this hides the spread that scenarios exist to show, and show both.

## Before sharing

Ask the user to approve each case's story and driver values. A scenario labelled "downside" sends a message to its readers; the user decides how cases are named and who sees them.
