---
name: historical-financials-cleanup
description: Brings past financial statements into a model so they tie to the source accounts, map cleanly to model line items from the trial balance, balance in every year, and separate one-off items from recurring performance, with every adjustment written down. Use when someone asks to "load the historicals", "map the trial balance to my model", "normalise EBITDA", "adjusted EBITDA", "adjust for one-offs", "calendarise a different year end", or when forecast ratios need a reliable base from past years.
license: MIT
---

# Historical Financials Cleanup and EBITDA Normalisation

Forecast assumptions are usually anchored on past ratios: growth, margins, collection days, capex as a share of sales. If the history is mapped wrongly, every anchor is wrong. This skill gets actuals into the model in a form that ties to the source and is fit to forecast from.

## Gather the source documents

Ask the user which of these exist and which they trust most.

- Audited or reviewed annual accounts, with notes.
- Management accounts (monthly or quarterly), which are faster but less checked.
- The trial balance or general ledger export for each period end.
- Any reconciliation between management and statutory numbers.

Use the same source type for every historical period where possible. If years come from different sources, flag it on the actuals sheet. Ask how many years are wanted; three is a common minimum to see a trend, but a business that changed shape recently may only have one or two relevant years.

## Map accounts to model lines

Build a mapping table rather than typing totals. Each ledger account maps to one model line.

```text
Account code | Account name          | Model line        | Statement | Flip
4000         | Product sales         | Revenue - product | IS        | -1
4100         | Service income        | Revenue - service | IS        | -1
5000         | Materials             | Cost of sales     | IS        | +1
1100         | Trade debtors         | Receivables       | BS        | +1
2100         | Trade creditors       | Payables          | BS        | -1
```

Most ledger exports show debits as positive and credits as negative, so revenue and payables arrive negative. The flip column turns them into the model's own sign convention (here every line shown positive, with costs subtracted in subtotals). Check which convention the export uses before trusting the example. Then sum the trial balance by model line with SUMIFS and apply the flip. Benefits: a new account in next year's ledger shows up as unmapped instead of vanishing, and a reviewer can trace any number back to account codes.

Add two checks: the sum of the raw mapped amounts, before any flip, equals the trial balance total (zero for a full trial balance), and the count of unmapped accounts is zero.

## Tie out before you analyse

- Each year's income statement totals match the source (revenue, gross profit, operating profit, net income).
- Each balance sheet balances and matches the source totals.
- Opening retained earnings plus net income less dividends, plus or minus any other movement the accounts disclose, equals closing retained earnings. If not, find the missing movement before going further.
- Comparative figures: if a later set of accounts restated the prior year, use the restated numbers and note it.

Do not proceed to ratios until every tie-out passes or each difference is explained in a note.

## Separate one-offs from the run rate

Forecasts should start from recurring performance. Typical items people adjust:

- Restructuring, redundancy or legal settlement costs that will not recur.
- Gains or losses on selling assets.
- Owner costs in a private company that a new owner would not bear, or below-market owner salaries that would need to rise.
- Revenue from a lost contract, or costs of a closed site.
- Accounting changes that affect comparability, such as a change in how leases are presented.

For each adjustment, record the amount, the year, the reason and the evidence. Show reported and adjusted figures side by side; never overwrite reported numbers. Be honest about direction: a list of adjustments that only ever increases profit is a warning sign, and a buyer or lender will read it that way. Ask the user to confirm each adjustment; it is their judgement and their name on the numbers.

## Different year ends and part years

If a year end moved, or an acquired business has a different one, convert to the model's periods. With monthly data, re-add months into the model's fiscal years. With only annual data, a time-weighted split is an estimate; label it as one, and be careful with seasonal businesses where a simple pro-rata split misleads.

A short first period (a stub) should not be compared with full years without annualising, and annualising a seasonal stub can mislead badly. Show the stub as it is and annualise only in a separate, labelled row.

## Ratios that seed the forecast

Once the history is clean, compute these for each year and look for the story behind changes:

- Revenue growth, gross margin, operating cost lines as a share of revenue.
- Receivable days, inventory days, payable days.
- Capex as a share of revenue and of depreciation.
- Effective tax rate (tax charge over profit before tax). It often differs from the headline rate; ask the user's accountant why before forecasting it.

## What to report to the user

List each source used, each tie-out result, each adjustment with its reason, and any number that could not be tied. Ask the user to confirm the adjustments before the forecast is built on them.
