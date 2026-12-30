---
name: working-capital-schedule
description: Forecasts receivables, inventory, payables, deferred revenue, accruals and prepayments using days, collection profiles or balance drivers, scaled correctly for monthly, quarterly or annual periods, and links the cash effect into the cash flow with the right sign. Use when someone asks "how do I forecast working capital", "DSO DIO DPO in a model", "receivables days formula", "change in net working capital", "why is my cash flow wrong when sales grow", "accounts receivable forecast", or needs a collections schedule.
license: MIT
---

# Working Capital Forecast (DSO, DIO, DPO)

Profitable businesses run out of cash when they grow, because customers pay later than suppliers must be paid. The working capital schedule is where a model captures that gap. Getting the period scaling and the sign right matters more here than anywhere else in a forecast.

## The core balances

| Balance | Driven by | Day count basis |
| --- | --- | --- |
| Trade receivables | Revenue (credit sales, ideally including sales tax if invoices include it) | Receivable days |
| Inventory | Cost of sales | Inventory days |
| Trade payables | Purchases, or cost of sales as a proxy | Payable days |
| Deferred revenue | Billings in advance | Months billed ahead |
| Accruals | Operating costs not yet invoiced | Days or months of cost |
| Prepayments | Costs paid in advance (rent, insurance, licences) | Months paid ahead |

Use the historical-financials work to compute each ratio for past periods first. The forecast inputs should start near those values unless the user names a reason to change.

## Scale days to the period length

The days method sets a closing balance from activity in the period:

```text
receivables = revenue in period / days in period x receivable days
inventory   = cost of sales in period / days in period x inventory days
payables    = purchases in period / days in period x payable days
```

The days in period come from the timeline (about 30 for a month, about 91 for a quarter, 365 or 366 for a year). The classic error is using 365 with monthly revenue, which shrinks receivables by a factor of about 12 and makes cash look far better than it is.

For monthly models, the days method breaks down when days exceed the period length and sales swing a lot, because 60 days of receivables really means two months of past sales, not 60/30 times this month's. Two better options:

- **Collection profile.** Take a share of each month's sales collected in that month, the next month, and later. Say 20% in the month, 70% next month, 9% the month after, 1% never collected. Receivables then equal sales not yet collected. This tracks seasonal businesses well.
- **Lagged sum.** For 60 days, receivables equal roughly the last two months of sales. Use when payment terms are uniform.

The profile shares are hypothetical above; take real ones from the user's aged receivables reports.

## Cash flow link and sign

The cash flow effect is the change in each balance, not the balance.

```text
Increase in receivables, inventory, prepayments  -> cash outflow (negative)
Increase in payables, accruals, deferred revenue -> cash inflow (positive)

cash effect of an asset balance     = opening balance - closing balance
cash effect of a liability balance  = closing balance - opening balance
```

For the first forecast period, the opening balance is the last actual balance sheet. Check that link explicitly; a wrong opening balance creates a one-time cash swing in the first forecast period that looks like a real event.

## Things experts look for

- **Inventory days on cost of sales, not revenue.** Using revenue understates days and mixes margin changes into stock.
- **Payables on purchases.** If inventory is growing, purchases exceed cost of sales. In a stock-heavy business, compute purchases = cost of sales + closing inventory - opening inventory, and drive payables from that.
- **Sales tax.** If invoices include sales tax, receivables include it too. Days computed on net revenue then look longer than the true terms. Either gross up revenue for the calculation or note the difference. Sales tax rules and filing timing vary by country; the tax owed to the authority is its own balance.
- **Bad debts.** Uncollected sales must leave receivables through a write-off or provision, or receivables grow forever.
- **Year-end distortion.** A balance sheet date can fall just before or after a big collection. Use an average of several month ends when setting days, if monthly data exists.
- **Negative working capital** is real for some businesses (customers pay up front, suppliers paid later). Do not "fix" it; check that it matches the business.
- **Growth sensitivity.** Ask the user to double revenue growth in a sensitivity run and look at the working capital line in the cash flow. In a business that gives credit, the cash tied up in receivables and stock must rise with faster growth. If it does not move, or turns into an inflow, the link is broken. Closing cash alone can still rise if margins are high, so check the working capital line itself.

## Hand the user the summary

Show each forecast day count next to its historical range, the cash tied up in working capital each year, and the change. Flag any input the agent set as a placeholder. Payment terms are commercial choices; any plan to change them with customers or suppliers is for the user to decide and negotiate.
