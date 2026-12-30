# Financial Model Review Checklist

Tick each item, or write the issue ID from the log next to it. Items marked N/A need a short reason.

## Structure

- [ ] Cover sheet states purpose, version, date, author and sign convention.
- [ ] Inputs, calculations and outputs are separate and flow one way.
- [ ] One timeline, linked by every sheet; the same column means the same period everywhere.
- [ ] No links to external files, or each one is listed and justified.
- [ ] No hidden sheets, rows or columns that hold logic.
- [ ] No merged cells inside calculation areas.
- [ ] Macros, if any, are listed and their purpose is written down.

## Integrity

- [ ] Balance sheet balances in every period of every scenario.
- [ ] Balance sheet cash equals closing cash on the cash flow statement.
- [ ] Historical periods tie to the source accounts.
- [ ] Master check exists, is shown on outputs and currently passes.
- [ ] No error values anywhere in the model.
- [ ] Circular references are absent, or intentional, documented and protected by a breaker switch.

## Formulas

- [ ] Each row uses one consistent formula across periods.
- [ ] No typed numbers inside formulas, except labelled constants.
- [ ] No typed numbers in calculation rows (plugs).
- [ ] Lookups use exact match where exact match is meant. VLOOKUP and MATCH default to approximate match when the last argument is left out, which returns a wrong row without an error.
- [ ] Sums include every row they should, including rows added later.
- [ ] Fragile functions (OFFSET, INDIRECT) are avoided or justified.

## Timing and units

- [ ] Period flags switch on the correct dates.
- [ ] Annual inputs are converted correctly for monthly or quarterly periods (rates, days, salaries).
- [ ] Opening balances in the first forecast period link to the last actual balance sheet.
- [ ] Percentages, thousands and currency units are labelled and used consistently.
- [ ] Sign convention is followed everywhere.

## Schedules

- [ ] Revenue drivers reconcile to revenue; churn and growth rates match the period length.
- [ ] Fixed costs stay fixed in a downside; variable costs move with their driver.
- [ ] Working capital uses the right base (revenue, cost of sales, purchases) and days in period.
- [ ] Depreciation never exceeds cost; existing assets run off sensibly.
- [ ] Debt repayments never exceed balances; covenants use the agreement's definitions.
- [ ] Tax charge and tax paid are separated with a payable balance.
- [ ] Retained earnings roll forward with net income and dividends.

## Assumptions and outputs

- [ ] Every key input has a source, date and owner.
- [ ] Key inputs are compared with history; large departures have a written reason.
- [ ] Outputs show the live scenario name.
- [ ] Charts read the correct ranges and labels.
- [ ] Key ratios (margins, growth, days, returns) are plausible against history.
- [ ] Extreme input values do not produce errors or impossible balances.
- [ ] One forecast period has been traced by hand and matches.
