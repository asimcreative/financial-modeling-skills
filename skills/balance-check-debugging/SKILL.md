---
name: balance-check-debugging
description: Finds why a financial model's balance sheet does not balance, by locating the first broken period, reading the size and pattern of the difference, and testing each balance sheet movement against its cash flow line until the missing or wrong link is found, without plugging cash. Use when someone says "my balance sheet doesn't balance", "balance sheet out of balance in Excel", "balance check is not zero", "assets don't equal liabilities plus equity", "the model is out by a small amount", or "the difference grows every year".
license: MIT
---

# Fix a Balance Sheet That Does Not Balance

An unbalanced balance sheet is a symptom with only a few causes. Searching row by row is slow. Reading the shape of the difference first usually points to the cause in minutes. The goal is to fix the link, never to hide the gap.

## First, protect the file

Work on a copy. Ask the user before changing their model. Note the current difference in each period so you can see whether each fix helped.

If the model has an interest loop, set its circuit breaker to the non-circular option (interest on opening balances, or zero) before you start. A circular reference spreads a small error into every period and makes the pattern unreadable, and just switching off iterative calculation leaves stale values and circular-reference warnings instead. Turn the loop back on only after the balance is fixed, then check it still balances.

## Read the pattern

Write down the difference per period and look at it.

| Pattern | Likely cause |
| --- | --- |
| Out in the first actual period | Historical data entry or mapping; the source itself, if it was copied by hand |
| Zero in actuals, out from the first forecast period, same amount every period | An opening balance typed or linked to the wrong cell; a one-time item booked on one side only |
| Growing steadily each period | A recurring flow on one side only: a balance sheet line whose change is missing from the cash flow, or an income statement item that does not reach retained earnings |
| Equal to twice a known number | A sign error: something added instead of subtracted |
| Equal to a known number | That number is missing from one side. Search the model for it |
| Flickers or changes when you recalculate | Circularity or a volatile function |
| Out only in some periods | A flag or a date condition, such as a dividend or a loan event in that period |
| Tiny, like 0.0001 | Floating point rounding; set a tolerance in the check |

Also compare the difference with the change in each balance sheet line between the last good period and the first bad one. A match is often the answer.

## The movement test

This test checks every balance sheet line against the cash flow in the first bad period.

```text
For each balance sheet line except cash:
  implied cash  = -(closing - opening)  for an asset
                = +(closing - opening)  for a liability or equity line
  shown cash    = sum of the cash flow lines that belong to it
                  (fixed assets: depreciation added back - capex + disposal proceeds,
                   adjusted for any gain or loss;
                   retained earnings: net income - dividends paid)
  gap           = implied cash - shown cash
```

Lay it out as a table on a spare sheet. The gaps add up to the balance difference. Movements that never touch cash, such as a dividend declared but not yet paid, show equal and opposite gaps on two lines (here retained earnings and dividends payable). Pairs that cancel are fine. A gap with no partner is the break.

## Usual suspects, in order of how often they bite

1. A balance sheet line added late, with no cash flow line.
2. A working capital change with the wrong sign.
3. Retained earnings not linked to net income, or linked to a subtotal before tax or interest.
4. Disposals: proceeds in investing, but the net book value not removed from assets, or the gain counted twice.
5. Debt fees or capitalised interest that change the debt balance without passing through the cash flow or the income statement.
6. Tax: charge on the income statement, payment in the cash flow, but no tax payable roll-forward.
7. Opening balances for the first forecast period linked to the wrong column.
8. Rows that do not sum: a subtotal that misses a new line inserted below it.
9. Foreign currency: balances translated at one rate and flows at another, with no translation difference line in equity.

## Fix properly

- Repair the link at its source. Do not add a "balancing item" row, and do not set cash as the difference.
- After each fix, recalculate and record the new difference. If it changed but did not reach zero, there is more than one error; continue with the new pattern.
- When it balances, check that it still balances in every scenario and in the sensitivity runs. A link that only works in the base case is still broken.
- Add a check row for the error type found, so it is caught next time.

## Explain the fix to the user

Report each cause found, the cell or row changed, the before and after difference, and any judgement call (for example, where a foreign exchange difference was booked). Ask the user to confirm accounting treatments that depend on their policies.
