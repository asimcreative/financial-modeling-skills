---
name: model-layout-standards
description: Sets up the structure of a spreadsheet financial model so other people can follow, check and update it, with separate input, calculation and output areas, one timeline, consistent columns, cell colour rules, sign conventions, period flags and a checks sheet. Use when starting a new model in Excel or Google Sheets, when someone asks "how should I lay out my model", "financial modeling best practices", "my spreadsheet is a mess", "formatting standards for financial models", "input colour blue black green", or before handing a model to a reviewer.
license: MIT
---

# Financial Model Layout and Formatting Standards

A good layout lets a stranger find any number's source in under a minute. The rules below are a common, practical house style. If the user's firm or client already has a style guide, follow that instead and use this only to fill gaps.

## The sheet map

Keep the flow one way: inputs feed calculations, calculations feed outputs. Nothing on an output sheet should be typed in.

| Sheet | Holds | Never holds |
| --- | --- | --- |
| Cover | Model name, purpose, version, author, date, sheet list | Numbers |
| Inputs | Every assumption, scenario values, actuals if few | Formulas other than simple lookups |
| Actuals | Historical statements mapped to model lines | Forecast logic |
| Timing | The timeline and period flags | Business logic |
| Calculations | Revenue, costs, working capital, assets, debt, tax | Typed numbers |
| Statements | Income statement, balance sheet, cash flow | Typed numbers |
| Outputs | Summaries, charts, key ratios | Typed numbers |
| Checks | Every integrity test and one master check | Anything else |

Small models can merge calculation sheets. Very small models can live on one sheet if the three areas are clearly marked. The one-way flow is the rule that matters.

## One timeline, same columns everywhere

Build the time axis once on the Timing sheet and link every other sheet to it. Column G should mean the same period on every sheet. This one habit removes a whole class of errors where a formula picks up last year's number.

```text
Row   Label                 Formula idea
1     Period start          = previous period end + 1
2     Period end            = EOMONTH(period start, months per period - 1)
3     Period number         = previous + 1
4     Fiscal year           = derived from period end and fiscal year end month
5     Actual flag           = 1 if period end <= last actuals date, else 0
6     Forecast flag         = 1 - actual flag
7     Days in period        = period end - period start + 1
```

Flags are 1 or 0 and are multiplied into formulas, for example `= forecast_flag x driver_value + actual_flag x actual_value`. That keeps one formula across the whole row instead of a different formula where actuals end.

## Formula rules

- **One formula per row.** The same formula runs across every period column. If one column needs different logic, use a flag, not an edited cell.
- **No numbers typed inside formulas.** `=B5*1.2` hides an assumption. Put 1.2 on the inputs sheet with a label and a unit. Simple constants such as 12 months in a year or 100 to convert a percent are acceptable if labelled.
- **Short formulas.** If a formula needs a scroll to read, split it across helper rows. Reviewers check rows, not puzzles.
- **Avoid fragile functions.** INDIRECT builds references from text, so it does not follow rows or sheets that are moved or renamed. OFFSET hides what it points at from the audit tools. Both are volatile, recalculating on every change, which slows large files. Prefer INDEX with MATCH, or XLOOKUP where every user's software supports it.
- **No links to other files** unless the user insists. If they do, list each link on the cover sheet.
- **No merged cells, no hidden rows.** Use grouping to fold detail. Hidden rows are where errors live.
- **Each row has a label and a unit** (currency, units, %, days, x). Put units in their own column.

## Colour and sign conventions

A common convention, to confirm with the user:

- Inputs: blue font, often on a light fill.
- Formulas: black font.
- Links from another sheet: green font.
- Check cells: show green when passing and red when failing, using conditional formatting.

Pick one sign convention and write it on the cover. Two are common: costs shown as negative numbers so every subtotal is a simple sum, or costs shown as positive with subtraction in subtotals. Mixing them in one model is a classic source of wrong totals.

## The checks sheet

Collect every test in one place and add a master check that is 0 only when all pass. Show the master check on every output sheet header.

- Balance sheet balances in every period (difference within a small tolerance).
- Cash on the balance sheet equals closing cash on the cash flow.
- Sum of segment revenue equals total revenue.
- Actuals in the model equal the source accounts.
- No error values in output ranges (count of errors equals 0).

A check that was turned off "for now" must be listed on the cover as an open item.

## Versions and change notes

Save each meaningful change as a new version with a date in the file name, and keep a short change log on the cover: date, who, what changed, why. Never overwrite the version a decision was based on.

## Working on the user's file

When the user hands over an existing model, ask before restructuring it. Rearranging sheets breaks their links and their habits. Propose the layout changes as a list first, work on a copy, and keep the original untouched until they approve the result.
